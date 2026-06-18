Future release (next version)
=============================
- Fix dead demo server: repoint the WebSocket and address to lnbits.lightningpiggy.com / oink@lightningpiggy.com (was demo.lnpiggy.com, which is offline)
- Auto-reconnect with exponential backoff when the WebSocket drops
- XSS-safe comments: render via textContent instead of innerHTML
- Queue overlays so rapid zaps each display fully instead of clobbering each other
- Normalise LNbits comment arrays to a string
- Thousands-separated sat amounts
- Generate the QR dynamically from the LNURL (no stale QR.png to maintain)
- Confetti burst + bouncing pig + pop-in animation on each zap
- Respect prefers-reduced-motion
- White overlay text on a pink/gold gradient for legibility
- Swallow audio play() promise rejections (no console noise on autoplay-blocked tabs)
- Group configuration (host, read key, address, LNURL) at the top of the script for easy self-hosting
