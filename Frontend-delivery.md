To deliver web code, the server sets up a small web server to deliver the HTML, CSS and JS.

In **development** mode, the traffic is proxied to the Vite development server running on a different port.

In **production** mode, the server hosts the web resources itself. During build, the HTML, CSS and JS are generated from the Svelte application. For some compression levels, the compressed files are statically generated as well. When server initializes, it reads the frontend files into memory (given they don‘t exceed a maximum size; controlled by the ˋTOTAL_CACHE_SIZEˋ environment variable). When a file is requested, it is delivered to the user agent. 

Both approaches have the following advantages:
* no CORS is needed for the application
* single application bundle