wYOU



Interactive Liquid Glass computer screen ‘live wallpaper’ (and paper visuals). Controlled using live information sources and designed with no unnecessary bloat.



[Preview]



Why This Repository?



Many live wallpapers (both apps and pre-made options) either utilise excessive amounts of your computers graphics and memory resources – making them unusable for gaming – or are simply non-interactive video loops.



Initially I asked myself – what if I could create a live wallpaper which did actually feel ‘alive’, resembled a simple iOS style lock screen, provided factual information relating to today’s date (from history) and – crucially – didn’t use any of your GPUs resources once you opened a game?



This repository allows us to:



1. Open source wYOU to allow anyone to easily run their own (lightweight) interactive 1920x1080 Liquid Glass live wallpaper – controlled by a free to use Cloudflare Worker API.



2. Provide PaperVisuals (V1 Official Release) – our self developed, super-lightweight desktop wallpaper solution which competes with heavier live wallpaper applications, utilising near-zero memory resources.



3. Publicly chronicle our development process to support the creation, testing and improvement of products as we progress towards delivering both PaperVisuals 3 and a re-built wYOU (in 2027).



What is wYOU?



wYOU provides an interactive web-based live wallpaper which utilises Apple-style Liquid Glass together with live external APIs to provide:



Live On This Day History (Cloudflare Worker API) – Obtains historical facts for today’s date and displays them one-by-one (FACT 1/X) during a live 5 minute rotating glass timer. At midnight a new day starts and automatically switches to display facts for that days date.



Liquid Glass Transitions & Smart Dark Background – On each wallpaper refresh (or fast forward) a smooth Liquid Glass animation effect occurs. The background colour then changes from black (#000000) to a smartly chosen (limited darkness) hex colour. A high-contrast font colour is also automatically created to optimally match.



Interactive White Noise & Physics – Hundreds of white noise elements move naturally along the base of the screen. These then rotate around your mouse-pointer and explode on mouse-clicks. Physics effects can be toggled between several different styles including Fluid Waves, Gravity Pit, Constellation Net, Fireflies and Zen Drawing.



World Information & More – Provides world clock times, worldwide weather (both in °C and °F) and world news. Additional features include a fun ‘Guess the Year’ game, favourites system and personalised shortcut keys. An offline version of these features is also available.



PaperVisuals (V1 Official Release)



As well as wYOU, this project includes PaperVisuals – a self-developed, natively built Windows 10/11 desktop wallpaper application optimised for speed. Features include:



Automatic 0% GPU Usage whilst Gaming – When playing full screen games / software, PaperVisuals will automatically pause both its wallpaper and timers.



Over 50 Pre-Made Options – Alongside wYOU there are over 50 further pre-designed (and personalised) interactive light-weight wallpapers – available in space, nature and vintage themes.



Floating PaperVisuals Widgets – And animated mouse pointer ‘tails’.



How To Get Started



To run wYOU (within PaperVisuals or Lively Wallpaper):



PaperVisuals – Obtain PaperVisuals V1 from the Releases section of this website. Then run PaperVisuals.exe and choose the wYOU option from within the PaperVisuals wallpaper selection menu.



Lively Wallpaper – Simply drag the wYOU folder (comprising wallpaper.html, LivelyInfo.json and LivelyProperties.json) onto Lively Wallpaper.



To link to your own Cloudflare Worker API:



1. Set up a free Cloudflare account (at cloudflare.com).



2. Copy across the worker.js file from this repository and then click on Deploy.



3. Within wYOU settings (on your computer) enter your (protected) `*.workers.dev` URL.



Road to 2027



Phase 1 (Current) – Open-source wYOU and deliver PaperVisuals V1 Official Release (containing 50 pre-designed options together with personalisable shortcuts – plus world information and Cloudflare Worker API functionality).



Phase 2 – Collect user suggestions and develop additional customisable graphics processing (shaders). Further optimisations will also be undertaken.



Phase 3 (2027) – Deliver PaperVisuals 3 together with a fully re-built version of wYOU (from scratch).



Support & Removals



To report issues, or request removals – either use the in-application Report & Remove facility, or email us directly at wYouWallpapers@gmail.com.



License



MIT licensed. Developed by Sonic/EWI.
