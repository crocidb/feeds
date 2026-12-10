+++
title = "The Good-Enough Brachistochrone"
description = "This game should test your intuitive understanding of physics by asking you to find a good-enough brachistochrone. .gravity-race { margin: 1.65rem 0; } .gravity-race-chart { display: block; box-sizing: border-box; width: 100%; height: auto; aspect-ratio: 95 / 48; border: 1px so"
date = "2026-12-07T00:00:00Z"
url = "https://andreinc.net/2026/12/07/ten-ways-down/"
author = "Andrei Ciobanu"
text = ""
lastupdated = "2026-12-09T14:47:31.372804051Z"
seen = false
+++

This game should test your intuitive understanding of physics by asking you to find a *good-enough brachistochrone*.

 .gravity-race { margin: 1.65rem 0; } .gravity-race-chart { display: block; box-sizing: border-box; width: 100%; height: auto; aspect-ratio: 95 / 48; border: 1px solid #aaa; background: #f5f5f5; } .gravity-race-controls { display: flex; flex-wrap: wrap; align-items: end; gap: 0.45rem 0.65rem; margin: 0.55rem 0; } .gravity-race-scoreboard { display: flex; flex: 1 1 215px; flex-wrap: wrap; gap: 0.4rem 1rem; font: 0.85rem/1.35 monospace; } .gravity-race-scoreboard span { display: grid; } .gravity-race-speed-meter { --speed-tone: #dedede; -webkit-appearance: none; appearance: none; width: 7rem; height: 0.875rem; margin: 0; background: linear-gradient(90deg, #dedede, #000) center / 100% 0.375rem no-repeat; opacity: 1; } .gravity-race-speed-meter::-webkit-slider-runnable-track { height: 0.875rem; background: transparent; } .gravity-race-speed-meter::-moz-range-track { height: 0.875rem; background: transparent; } .gravity-race-speed-meter::-webkit-slider-thumb { -webkit-appearance: none; box-sizing: border-box; width: 0.75rem; height: 0.75rem; margin-top: 0.0625rem; border: 2px solid #fff; border-radius: 50%; background: var(--speed-tone); box-shadow: 0 0 0 1px #555; } .gravity-race-speed-meter::-moz-range-thumb { box-sizing: border-box; width: 0.75rem; height: 0.75rem; border: 2px solid #fff; border-radius: 50%; background: var(--speed-tone); box-shadow: 0 0 0 1px #555; } .gravity-race button { min-height: 34px; padding: 0.25rem 0.55rem; border: 1px solid #aaa; border-radius: 0.2rem; background: #f5f5f5; color: #222; font: inherit; font-size: 0.78rem; } .gravity-race button:hover:not(:disabled) { background: #e4e4e4; } .gravity-race button:disabled { cursor: default; } .gravity-race button:focus-visible { outline: 2px solid #555; outline-offset: 2px; } .gravity-race button[aria-pressed="true"] { border: 2px solid #222; background: #e4e4e4; } .gravity-race button[data-winner] { background: #222; border-color: #222; color: #fff; } .gravity-race button[data-run] { background: #222; border-color: #222; color: #fff; } .gravity-race button[data-run]:disabled { opacity: 0.55; } .gravity-race button[data-run]:hover:not(:disabled) { background: #444; } .gravity-race-status { margin: 0.45rem 0; min-height: 1.5em; color: #444; font-size: 0.82rem; } .gravity-race-final { margin: 0.45rem 0; padding: 0.5rem 0.65rem; background: #e8e8e8; font-weight: bold; } .gravity-race-tracks { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 103px), 1fr)); gap: 0.35rem; margin: 0.55rem 0; } .gravity-race-tracks button { min-width: 0; padding: 0.25rem 0.3rem; text-align: left; } .gravity-race-tracks canvas { display: block; width: 100%; height: auto; background: #f5f5f5; } .gravity-race-time { display: block; min-height: 1.35em; font: 0.74rem/1.35 monospace; }

Round **1 / 10** Score **0**  Starting speed **–**

Place bet and run

Pick a winner.