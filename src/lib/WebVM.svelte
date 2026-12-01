<script>
	import { onMount, tick } from 'svelte';
	import { get } from 'svelte/store';
	import SideBar from '$lib/SideBar.svelte';
	import '$lib/global.css';
	import '@xterm/xterm/css/xterm.css'
	import '@fortawesome/fontawesome-free/css/all.min.css'
	import { networkInterface, networkData, startLogin } from '$lib/network.js'
	import { cpuActivity, diskActivity, cpuPercentage, diskLatency } from '$lib/activities.js'
	import { introMessage, errorMessage, unexpectedErrorMessage } from '$lib/messages.js'
	import { displayConfig, handleToolImpl } from '$lib/anthropic.js'
	import { tryPlausible } from '$lib/plausible.js'

	export let configObj = null;
	export let processCallback = null;
	export let cacheId = null;
	export let cpuActivityEvents = [];
	export let diskLatencies = [];
	export let activityEventsInterval = 0;

	var term = null;
	var cx = null;
	var fitAddon = null;
	var cxReadFunc = null;
	var blockCache = null;
	var frameBenchOutputDevice = null;
	var frameBenchWorkingDirectory = "/home/user";
	var frameBenchRunSequence = 0;
	var processCount = 0;
	var curVT = 0;
	var sideBarPinned = false;
	function writeData(buf, vt)
	{
		if(vt != 1)
			return;
		term.write(new Uint8Array(buf));
	}
	function readData(str)
	{
		if(cxReadFunc == null)
			return;
		for(var i=0;i<str.length;i++)
			cxReadFunc(str.charCodeAt(i));
	}
	function printMessage(msg)
	{
		for(var i=0;i<msg.length;i++)
			term.write(msg[i] + "\n");
	}
	function expireEvents(list, curTime, limitTime)
	{
		while(list.length > 1)
		{
			if(list[1].t < limitTime)
			{
				list.shift();
			}
			else
			{
				break;
			}
		}
	}
	function cleanupEvents()
	{
		var curTime = Date.now();
		var limitTime = curTime - 10000;
		expireEvents(cpuActivityEvents, curTime, limitTime);
		computeCpuActivity(curTime, limitTime);
		if(cpuActivityEvents.length == 0)
		{
			clearInterval(activityEventsInterval);
			activityEventsInterval = 0;
		}
	}
	function computeCpuActivity(curTime, limitTime)
	{
		var totalActiveTime = 0;
		var lastActiveTime = limitTime;
		var lastWasActive = false;
		for(var i=0;i<cpuActivityEvents.length;i++)
		{
			var e = cpuActivityEvents[i];
			// NOTE: The first event could be before the limit,
			//       we need at least one event to correctly mark
			//       active time when there is long time under load
			var eTime = e.t;
			if(eTime < limitTime)
				eTime = limitTime;
			if(e.state == "ready")
			{
				// Inactive state, add the time from lastActiveTime
				totalActiveTime += (eTime - lastActiveTime);
				lastWasActive = false;
			}
			else
			{
				// Active state
				lastActiveTime = eTime;
				lastWasActive = true;
			}
		}
		// Add the last interval if needed
		if(lastWasActive)
		{
			totalActiveTime += (curTime - lastActiveTime);
		}
		cpuPercentage.set(Math.ceil((totalActiveTime / 10000) * 100));
	}
	function hddCallback(state)
	{
		diskActivity.set(state != "ready");
	}
	function latencyCallback(latency)
	{
		diskLatencies.push(latency);
		if(diskLatencies.length > 30)
			diskLatencies.shift();
		// Average the latency over at most 30 blocks
		var total = 0;
		for(var i=0;i<diskLatencies.length;i++)
			total += diskLatencies[i];
		var avg = total / diskLatencies.length;
		diskLatency.set(Math.ceil(avg));
	}
	function cpuCallback(state)
	{
		cpuActivity.set(state != "ready");
		var curTime = Date.now();
		var limitTime = curTime - 10000;
		expireEvents(cpuActivityEvents, curTime, limitTime);
		cpuActivityEvents.push({t: curTime, state: state});
		computeCpuActivity(curTime, limitTime);
		// Start an interval timer to cleanup old samples when no further activity is received
		if(activityEventsInterval != 0)
			clearInterval(activityEventsInterval);
		activityEventsInterval = setInterval(cleanupEvents, 2000);
	}
	function computeXTermFontSize()
	{
		return parseInt(getComputedStyle(document.body).fontSize);
	}
	function setScreenSize(display)
	{
		var internalMult = 1.0;
		var displayWidth = display.offsetWidth;
		var displayHeight = display.offsetHeight;
		var minWidth = 1024;
		var minHeight = 768;
		if(displayWidth < minWidth)
			internalMult = minWidth / displayWidth;
		if(displayHeight < minHeight)
			internalMult = Math.max(internalMult, minHeight / displayHeight);
		var internalWidth = Math.floor(displayWidth * internalMult);
		var internalHeight = Math.floor(displayHeight * internalMult);
		cx.setKmsCanvas(display, internalWidth, internalHeight);
		// Compute the size to be used for AI screenshots
		var screenshotMult = 1.0;
		var maxWidth = 1024;
		var maxHeight = 768;
		if(internalWidth > maxWidth)
			screenshotMult = maxWidth / internalWidth;
		if(internalHeight > maxHeight)
			screenshotMult = Math.min(screenshotMult, maxHeight / internalHeight);
		var screenshotWidth = Math.floor(internalWidth * screenshotMult);
		var screenshotHeight = Math.floor(internalHeight * screenshotMult);
		// Track the state of the mouse as requested by the AI, to avoid losing the position due to user movement
		displayConfig.set({width: screenshotWidth, height: screenshotHeight, mouseMult: internalMult * screenshotMult});
	}
	var curInnerWidth = 0;
	var curInnerHeight = 0;
	function handleResize()
	{
		// Avoid spurious resize events caused by the soft keyboard
		if(curInnerWidth == window.innerWidth && curInnerHeight == window.innerHeight)
			return;
		curInnerWidth = window.innerWidth;
		curInnerHeight = window.innerHeight;
		triggerResize();
	}
	function triggerResize()
	{
		term.options.fontSize = computeXTermFontSize();
		fitAddon.fit();
		const display = document.getElementById("display");
		if(display)
			setScreenSize(display);
	}
	async function initTerminal()
	{
		const { Terminal } = await import('@xterm/xterm');
		const { FitAddon } = await import('@xterm/addon-fit');
		const { WebLinksAddon } = await import('@xterm/addon-web-links');
		term = new Terminal({cursorBlink:true, convertEol:true, fontFamily:"monospace", fontWeight: 400, fontWeightBold: 700, fontSize: computeXTermFontSize()});
		fitAddon = new FitAddon();
		term.loadAddon(fitAddon);
		var linkAddon = new WebLinksAddon();
		term.loadAddon(linkAddon);
		const consoleDiv = document.getElementById("console");
		term.open(consoleDiv);
		term.scrollToTop();
		fitAddon.fit();
		window.addEventListener("resize", handleResize);
		term.focus();
		term.onData(readData);
		// Avoid undesired default DnD handling
		function preventDefaults (e) {
			e.preventDefault()
			e.stopPropagation()
		}
		consoleDiv.addEventListener("dragover", preventDefaults, false);
		consoleDiv.addEventListener("dragenter", preventDefaults, false);
		consoleDiv.addEventListener("dragleave", preventDefaults, false);
		consoleDiv.addEventListener("drop", preventDefaults, false);
		curInnerWidth = window.innerWidth;
		curInnerHeight = window.innerHeight;
		if(configObj.printIntro)
			printMessage(introMessage);
		try
		{
			await initCheerpX();
		}
		catch(e)
		{
			printMessage(unexpectedErrorMessage);
			printMessage([e.toString()]);
			return;
		}
	}
	function handleActivateConsole(vt)
	{
		if(curVT == vt)
			return;
		curVT = vt;
		if(vt != 7)
			return;
		// Raise the display to the foreground
		const display = document.getElementById("display");
		display.parentElement.style.zIndex = 5;
		tryPlausible("Display activated");
	}
	function handleProcessCreated()
	{
		processCount++;
		if(processCallback)
			processCallback(processCount);
	}
	async function initCheerpX()
	{
		const CheerpX = await import('@leaningtech/cheerpx');
		var blockDevice = null;
		switch(configObj.diskImageType)
		{
			case "cloud":
				try
				{
					blockDevice = await CheerpX.CloudDevice.create(configObj.diskImageUrl);
				}
				catch(e)
				{
					// Report the failure and try again with plain HTTP
					var wssProtocol = "wss:";
					if(configObj.diskImageUrl.startsWith(wssProtocol))
					{
						// WebSocket protocol failed, try agin using plain HTTP
						tryPlausible("WS Disk failure");
						blockDevice = await CheerpX.CloudDevice.create("https:" + configObj.diskImageUrl.substr(wssProtocol.length));
					}
					else
					{
						// No other recovery option
						throw e;
					}
				}
				break;
			case "bytes":
				blockDevice = await CheerpX.HttpBytesDevice.create(configObj.diskImageUrl);
				break;
			case "github":
				blockDevice = await CheerpX.GitHubDevice.create(configObj.diskImageUrl);
				break;
			default:
				throw new Error("Unrecognized device type");
		}
		blockCache = await CheerpX.IDBDevice.create(cacheId);
		var overlayDevice = await CheerpX.OverlayDevice.create(blockDevice, blockCache);
		var webDevice = await CheerpX.WebDevice.create("");
		var documentsDevice = await CheerpX.WebDevice.create("documents");
		var dataDevice = await CheerpX.DataDevice.create();
		// A separate IndexedDB-backed mount lets Frame Bench retrieve stdout,
		// stderr, and the exit status without scraping the visible terminal.
		frameBenchOutputDevice = await CheerpX.IDBDevice.create(String(cacheId || "webvm") + "-framebench-output");
		var mountPoints = [
			// The root filesystem, as an Ext2 image
			{type:"ext2", dev:overlayDevice, path:"/"},
			// Access to files on the Web server, relative to the current page
			{type:"dir", dev:webDevice, path:"/web"},
			// Access to read-only data coming from JavaScript
			{type:"dir", dev:dataDevice, path:"/data"},
			// Private output files shared with the Frame Bench parent page.
			{type:"dir", dev:frameBenchOutputDevice, path:"/framebench-output"},
			// Automatically created device files
			{type:"devs", path:"/dev"},
			// Pseudo-terminals
			{type:"devpts", path:"/dev/pts"},
			// The Linux 'proc' filesystem which provides information about running processes
			{type:"proc", path:"/proc"},
			// The Linux 'sysfs' filesystem which is used to enumerate emulated devices
			{type:"sys", path:"/sys"},
			// Convenient access to sample documents in the user directory
			{type:"dir", dev:documentsDevice, path:"/home/user/documents"}
		];
		try
		{
			cx = await CheerpX.Linux.create({mounts: mountPoints, networkInterface: networkInterface});
		}
		catch(e)
		{
			printMessage(errorMessage);
			printMessage([e.toString()]);
			return;
		}
		cx.registerCallback("cpuActivity", cpuCallback);
		cx.registerCallback("diskActivity", hddCallback);
		cx.registerCallback("diskLatency", latencyCallback);
		cx.registerCallback("processCreated", handleProcessCreated);
		term.scrollToBottom();
		cxReadFunc = cx.setCustomConsole(writeData, term.cols, term.rows);
		frameBenchVmReady = true;
		frameBenchPost({ type: "webvm:ready", ready: true });
		const display = document.getElementById("display");
		if(display)
		{
			setScreenSize(display);
			cx.setActivateConsole(handleActivateConsole);
		}
		// Run the command in a loop, in case the user exits
		while (true)
		{
			await cx.run(configObj.cmd, configObj.args, configObj.opts);
		}
	}

	onMount(() => {
		window.addEventListener("message", handleFrameBenchInit);
		initTerminal();
		return () => window.removeEventListener("message", handleFrameBenchInit);
	});
	async function handleConnect()
	{
		// NOTE: Logging in with an auth key produces no login URL
		if(networkInterface.authKey)
		{
			networkData.connectionState.set("LOGINSTARTING");
			cx.networkLogin();
			return;
		}
		const w = window.open("login.html", "_blank");
		cx.networkLogin();
		try
		{
			w.location.href = await startLogin();
		}
		catch(e)
		{
			w.close();
			console.warn(e);
		}
	}
	async function handleReset()
	{
		// Be robust before initialization
		if(blockCache == null)
			return;
		await blockCache.reset();
		location.reload();
	}

	// Frame Bench bridge. The parent is a local file (opaque origin "null"),
	// so use a transferred MessagePort rather than trusting window messages for commands.
	let frameBenchPort = null;
	let frameBenchVmReady = false;
	let frameBenchCommandBusy = false;
	function frameBenchPost(message) {
		if (frameBenchPort) frameBenchPort.postMessage({ source: "webvm-framebench", ...message });
	}
	async function readFrameBenchOutput(path) {
		const blob = await frameBenchOutputDevice.readFileAsBlob(path);
		return blob ? await blob.text() : "";
	}
	async function handleFrameBenchCommand(data) {
		const requestId = typeof data.requestId === "string" ? data.requestId.slice(0, 100) : "";
		const command = data.command;
		if (!requestId) return;
		if (typeof command !== "string" || !command.trim() || command.length > 20000 || command.includes("\0")) {
			frameBenchPost({ type: "webvm:result", requestId, ok: false, error: "Invalid command. Commands must be 1–20,000 characters." });
			return;
		}
		if (!frameBenchVmReady || !cx || !frameBenchOutputDevice) {
			frameBenchPost({ type: "webvm:result", requestId, ok: false, error: "The WebVM Linux environment is not ready yet." });
			return;
		}
		if (frameBenchCommandBusy) {
			frameBenchPost({ type: "webvm:result", requestId, ok: false, error: "WebVM is already executing another command." });
			return;
		}
		frameBenchCommandBusy = true;
		frameBenchPost({ type: "webvm:command-started", requestId });
		const runId = "run-" + (++frameBenchRunSequence);
		const stdoutPath = "/" + runId + ".stdout";
		const stderrPath = "/" + runId + ".stderr";
		const statusPath = "/" + runId + ".status";
		const cwdPath = "/" + runId + ".cwd";
		try {
			// Run Bash as a separate CheerpX process. Output is redirected to the
			// private IDB mount, so it never has to be reconstructed from xterm rows.
			// The working directory is carried between calls for normal "cd" usage.
			const script = 'eval "$1" > /framebench-output/' + runId + '.stdout 2> /framebench-output/' + runId + '.stderr; __fb_status=$?; printf "%s" "$__fb_status" > /framebench-output/' + runId + '.status; pwd > /framebench-output/' + runId + '.cwd';
			const runOptions = { ...(configObj.opts || {}), cwd: frameBenchWorkingDirectory };
			const result = await cx.run("/bin/bash", ["-c", script, "framebench", command], runOptions);
			const [stdout, stderr, statusText, cwdText] = await Promise.all([
				readFrameBenchOutput(stdoutPath),
				readFrameBenchOutput(stderrPath),
				readFrameBenchOutput(statusPath),
				readFrameBenchOutput(cwdPath)
			]);
			if (cwdText.trim().startsWith("/")) frameBenchWorkingDirectory = cwdText.trim();
			const exitCode = statusText.trim() === "" ? result.status : Number.parseInt(statusText.trim(), 10);
			const maxOutput = 30000;
			const combined = (stdout + (stderr ? (stdout ? "\\n" : "") + stderr : "")).slice(-maxOutput);
			frameBenchPost({
				type: "webvm:result",
				requestId,
				ok: true,
				output: combined,
				stdout: stdout.slice(-maxOutput),
				stderr: stderr.slice(-maxOutput),
				exitCode: Number.isFinite(exitCode) ? exitCode : result.status,
				cwd: frameBenchWorkingDirectory
			});
		} catch (error) {
			frameBenchPost({ type: "webvm:result", requestId, ok: false, error: String(error?.message || error) });
		} finally {
			// Keep the IndexedDB output area small; these files are temporary.
			try {
				await cx.run("/bin/rm", ["-f", "/framebench-output/" + runId + ".stdout", "/framebench-output/" + runId + ".stderr", "/framebench-output/" + runId + ".status", "/framebench-output/" + runId + ".cwd"]);
			} catch (_) {}
			frameBenchCommandBusy = false;
		}
	}
	function handleFrameBenchPortMessage(event) {
		const data = event.data;
		if (!data || typeof data !== "object") return;
		if (data.type === "framebench:ping") {
			frameBenchPost({ type: "webvm:status", ready: frameBenchVmReady, busy: frameBenchCommandBusy });
		} else if (data.type === "framebench:run") {
			handleFrameBenchCommand(data);
		}
	}
	function handleFrameBenchInit(event) {
		if (event.source !== window.parent || event.origin !== "null" || !event.ports || !event.ports[0] || frameBenchPort)
			return;
		frameBenchPort = event.ports[0];
		frameBenchPort.onmessage = handleFrameBenchPortMessage;
		frameBenchPort.start();
		frameBenchPost({ type: "webvm:connected", ready: frameBenchVmReady });
	}

	async function handleTool(tool)
	{
		return await handleToolImpl(tool, term);
	}
	async function handleSidebarPinChange(event)
	{
		sideBarPinned = event.detail;
		// Make sure the pinning state of reflected in the layout
		await tick();
		// Adjust the layout based on the new sidebar state
		triggerResize();
	}
</script>

<main class="relative w-full h-full">
	<div class="absolute top-0 bottom-0 left-0 right-0">
		<SideBar on:connect={handleConnect} on:reset={handleReset} handleTool={!configObj.needsDisplay || curVT == 7 ? handleTool : null} on:sidebarPinChange={handleSidebarPinChange}>
			<slot></slot>
		</SideBar>
		{#if configObj.needsDisplay}
			<div class="absolute top-0 bottom-0 {sideBarPinned ? 'left-[23.5rem]' : 'left-14'} right-0">
				<canvas class="w-full h-full cursor-none" id="display"></canvas>
			</div>
		{/if}
		<div class="absolute top-0 bottom-0 {sideBarPinned ? 'left-[23.5rem]' : 'left-14'} right-0 p-1 scrollbar" id="console">
		</div>
	</div>
</main>
