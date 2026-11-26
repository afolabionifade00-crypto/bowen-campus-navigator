
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bowen Campus Navigator</title>


<link
    rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
/>

<style>
:root{--forest-950:#092b20;--forest-900:#103b2b;--forest-800:#145239;--forest-700:#176744;--forest-600:#208052;--mint-100:#e8f5ed;--mint-50:#f3faf5;--ink:#17251d;--muted:#6b7b70;--line:#e1eae3;--page:#f3f7f3;--shadow:0 14px 38px rgba(17,57,39,.08)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;color:var(--ink);background:radial-gradient(ellipse at top left,#e6f3e9 0,transparent 34rem),var(--page);font-family:Inter,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;line-height:1.55}header{padding:34px 24px;background:linear-gradient(120deg,var(--forest-950),var(--forest-800) 68%,#24734c);color:#fff;box-shadow:0 8px 24px #103b2b18}header h1{max-width:1180px;margin:0 auto;font-size:clamp(27px,4vw,38px);letter-spacing:-.04em}header p{max-width:1180px;margin:8px auto 0;color:#d6e9dd}main{width:min(1180px,calc(100% - 32px));margin:28px auto 44px;display:grid;gap:20px}main section{background:#fff;border:1px solid var(--line);border-radius:20px;padding:24px;box-shadow:var(--shadow);min-width:0}h2{margin:0 0 14px;color:var(--forest-900);font-size:21px;letter-spacing:-.02em}p{color:var(--muted)}input{width:100%;max-width:100%;padding:13px 15px;margin:5px 0 10px;border:1px solid #cfddd2;border-radius:12px;background:#fbfdfb;color:var(--ink);font:inherit;outline:none}input:focus{border-color:var(--forest-600);box-shadow:0 0 0 3px #20805220}button{border:0;border-radius:12px;padding:11px 16px;margin:4px 5px 4px 0;background:var(--forest-700);color:white;font:inherit;font-weight:650;cursor:pointer;transition:transform .15s,background .15s}button:hover{background:var(--forest-900);transform:translateY(-1px)}button:focus-visible{outline:3px solid #8bc6a0;outline-offset:2px}#map{height:470px;width:100%;border-radius:18px;border:2px solid #c6ddcb;overflow:hidden;margin:16px 0;box-shadow:0 10px 28px #163e2b20;background:#e4efdf}#map .leaflet-tile{filter:saturate(1.12) contrast(1.02)}#map .leaflet-control-zoom a{color:#174b35;border-color:#d6e5d9}#map .leaflet-popup-content-wrapper,#map .leaflet-popup-tip{border-radius:12px}#navigationDashboard,#directions,.location-controls{padding:18px;margin-top:16px;border:1px solid var(--line);border-radius:16px;background:var(--mint-50)}#currentInstruction{font-weight:650;color:var(--forest-900)}.route-summary{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin:12px 0}.route-stat{background:#fff;border:1px solid var(--line);border-radius:12px;padding:12px}.route-stat strong{display:block;font-size:18px;color:var(--forest-900)}.route-stat span{font-size:12px;color:var(--muted)}.route-note{grid-column:1/-1;font-size:13px;color:var(--muted)}.progress-track{height:9px;background:#dfece2;border-radius:999px;overflow:hidden}.progress-track #routeProgress{height:100%;width:0;background:linear-gradient(90deg,var(--forest-700),#7fbe91);border-radius:999px}#stepsList{padding-left:24px}#stepsList li{padding:7px 0;color:var(--ink)}#locationDirectory,.location-directory{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:10px}.location-directory button{width:100%;text-align:left;background:var(--mint-50);color:var(--forest-900);border:1px solid var(--line);padding:13px;border-radius:12px}.location-directory button:hover{background:var(--mint-100)}
.category-filters{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0 16px}.category-filters button{margin:0;padding:8px 13px;border:1px solid var(--line);background:#f2f7f3;color:var(--forest-900);border-radius:999px;font-size:13px}.category-filters button.active{background:var(--forest-800);color:#fff;border-color:var(--forest-800)}footer{text-align:center;padding:22px;background:var(--forest-950);color:#d6e9dd}footer p{color:#d6e9dd;margin:0}

/* Cleaner, less crowded layout */
body{background:#f6f8f6}
header{padding:24px 22px}
header h1{font-size:clamp(25px,3vw,32px)}
header p{margin-top:4px}
main{width:min(1080px,calc(100% - 28px));margin:20px auto 30px;gap:14px}
main section{padding:19px 21px;border-radius:15px;box-shadow:0 4px 16px rgba(17,57,39,.045)}
h2{font-size:19px;margin-bottom:10px}
#map{height:430px;margin:12px 0}
#navigationDashboard,#directions,.location-controls{padding:13px;margin-top:12px;border-radius:12px}
.location-directory{grid-template-columns:repeat(auto-fit,minmax(155px,1fr));gap:7px}
.location-directory button{padding:10px 12px;margin:0;font-size:14px}
input{padding:11px 13px;border-radius:10px}
button{padding:10px 13px;margin:3px 4px 3px 0;border-radius:10px}
details{border:1px solid var(--line);border-radius:12px;padding:12px 14px;background:#fbfdfb}
summary{cursor:pointer;color:var(--forest-900);font-weight:650}
#locationDirectory{margin-top:12px}
.voice-buttons{display:flex;flex-wrap:wrap;gap:5px;margin-top:12px}
#voiceControls{margin-top:10px}
footer{padding:17px}


/* Visual upgrade: campus-atlas dashboard, while preserving existing controls and scripts */
:root{--forest-950:#07182b;--forest-900:#0b2340;--forest-800:#123457;--forest-700:#1769bd;--forest-600:#2684e8;--mint-50:#f0f6fc;--mint-100:#e0edfa;--page:#e8eef5;--ink:#172b43;--muted:#60758c;--line:#cfdae8;--shadow:0 12px 32px rgba(5,25,48,.12)}
body{background:linear-gradient(135deg,#eaf1f8,#dce8f1 55%,#e7f0e9);color:var(--ink)}
header{padding:20px 26px;background:linear-gradient(115deg,#07182b,#123457 68%,#1769bd);border-bottom:3px solid #3a9b78;box-shadow:0 8px 28px #07182b35;position:relative;overflow:hidden}
header:after{content:"";position:absolute;width:250px;height:250px;border:1px solid #ffffff18;border-radius:50%;right:7%;top:-170px;box-shadow:0 0 0 28px #ffffff08,0 0 0 56px #ffffff06;pointer-events:none}
header h1{font-size:clamp(25px,3vw,34px);letter-spacing:-.04em}header h1:before{content:"🧭 ";}header p{font-size:14px;letter-spacing:.03em}
main{width:min(1440px,calc(100% - 28px));margin:18px auto 28px;grid-template-columns:minmax(280px,.78fr) minmax(0,1.7fr);gap:14px;align-items:start}
main section{padding:18px;background:rgba(255,255,255,.94);border:1px solid #d1deeb;border-radius:17px;box-shadow:0 8px 22px #12345712;min-width:0}
main section:nth-child(1),#campusDirectorySection{grid-column:1;}
main section:nth-child(3){grid-column:2;grid-row:1 / span 3;}
main section:nth-child(4){grid-column:1;}
h2{font-size:18px;color:#123457;display:flex;align-items:center;gap:8px}h2:before{content:"";width:4px;height:19px;border-radius:4px;background:linear-gradient(#2684e8,#38a879);display:inline-block}
input{border-radius:11px;border:1px solid #c6d5e5;background:#f7faff;padding:12px 13px}input:focus{border-color:#2684e8;box-shadow:0 0 0 3px #2684e81c}
button{background:linear-gradient(135deg,#1976d2,#12549c);border-radius:10px;padding:10px 13px;box-shadow:0 3px 8px #12549c20}button:hover{background:linear-gradient(135deg,#12549c,#0b315c)}
#map{height:min(68vh,700px);min-height:430px;border:2px solid #fff;border-radius:15px;box-shadow:0 10px 28px #07182b24;margin:12px 0;background:#dbe8d7}
.location-controls,#navigationDashboard,#directions{background:linear-gradient(145deg,#f5f9fd,#eaf2f9);border-color:#d1deeb;border-radius:13px;padding:14px}
#navigationDashboard{border-left:4px solid #2684e8}#directions{border-left:4px solid #38a879}
#currentInstruction{color:#123457}#stepsList li{padding:9px 10px;margin:5px 0;background:#fff;border:1px solid #e0e9f2;border-radius:9px}
#locationDirectory,.location-directory{grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:8px}.location-directory button{background:#f0f6fc;color:#123457;border-color:#d4e1ee;box-shadow:none;padding:10px;font-size:13px}.location-directory button:hover{background:#dcecfb}
details{border:1px solid #d9e4ef;border-radius:11px;padding:11px;background:#f8fbff}summary{cursor:pointer;font-weight:700;color:#123457;padding:3px}
.route-stat{background:#fff;border-color:#d8e4ef}footer{background:#07182b;padding:16px}
.leaflet-container{font-family:Inter,system-ui,sans-serif}.leaflet-popup-content-wrapper{border-radius:10px}.leaflet-control-zoom a{color:#123457!important}




/* Bowen-inspired 2D campus-map finish: clearer roads, softer greens, and legible route overlays. */
#map{background:#e6efdc;border:3px solid #d0e3cf;box-shadow:0 14px 34px rgba(22,70,43,.18)}
#map .leaflet-tile{filter:saturate(1.18) contrast(1.04) brightness(1.015)}
#map .leaflet-overlay-pane path{stroke-linecap:round;stroke-linejoin:round}
#map .leaflet-marker-icon{filter:drop-shadow(0 2px 3px rgba(12,35,24,.25))}
#map .leaflet-popup-content-wrapper{background:#fffdf7;color:#193b2b;border:1px solid #d8e7d6;box-shadow:0 8px 22px rgba(22,70,43,.18)}
#map .leaflet-popup-tip{background:#fffdf7}
#map .leaflet-control-zoom{border:1px solid #c6dcc8!important;border-radius:12px!important;overflow:hidden;box-shadow:0 5px 16px #183d2920}
#map .leaflet-control-zoom a{background:#fffdf7!important;color:#205b3d!important}
#map .leaflet-control-attribution{background:rgba(255,253,247,.88)!important;border-radius:7px 0 0 0}
@media(min-width:900px){#map{height:560px}}


/* Named campus markers: pictogram plus readable place label, Google-Maps-style. */
.campus-place-marker{background:transparent;border:0;overflow:visible!important;z-index:1000!important;pointer-events:auto}
.campus-place-marker .place-tag{display:inline-flex;position:absolute;left:50%;top:50%;align-items:center;gap:5px;white-space:nowrap;padding:4px 8px 4px 5px;border:1px solid rgba(20,52,87,.22);border-radius:999px;background:rgba(255,255,255,.96);color:#17334d;font:700 11px/1.2 Inter,system-ui,sans-serif;box-shadow:0 2px 7px rgba(7,24,43,.22);transform:translate(-50%,-50%);}
.place-info-card{min-width:210px;color:#17334d}.place-info-head{display:flex;align-items:center;gap:10px;margin-bottom:8px}.place-info-icon{width:38px;height:38px;display:grid;place-items:center;border-radius:12px;background:#e8f5ed;font-size:22px}.place-info-title{font-size:15px;font-weight:800}.place-info-category{font-size:12px;color:#60758c}.place-info-description{font-size:12px;line-height:1.45;color:#52677c;margin:8px 0 12px}.place-info-action{width:100%;margin:0!important;background:linear-gradient(135deg,#1976d2,#12549c);color:#fff!important;text-align:center!important}.campus-place-marker .place-symbol{display:inline-grid;place-items:center;width:20px;height:20px;border-radius:50%;background:#e8f2fb;font-size:13px}
.campus-place-marker.hostel .place-symbol{background:#e8f5ed}
.campus-place-marker.food .place-symbol{background:#fff1dc}
.campus-place-marker.academic .place-symbol{background:#e9edff}
.campus-place-marker.facility .place-symbol{background:#f1eaff}

.live-navigation-controls{display:flex;flex-wrap:wrap;align-items:center;gap:8px;margin:12px 0}.live-navigation-controls span{font-size:13px;color:var(--muted)}#liveNavigationButton{background:#1769bd}#liveNavigationButton:hover{background:#10549b}

/* Mobile-first touch and layout refinement */




.favorite-toggle{display:inline-flex;align-items:center;justify-content:center;min-width:42px;width:auto!important;margin-top:6px!important;background:#fff7df!important;color:#765300!important;border:1px solid #ead9a4!important}
.favorite-toggle.is-favorite{background:#fff0c2!important;color:#805900!important}
.favorite-place{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:9px;border:1px solid #dbe7dd;border-radius:12px;background:#f7fbf8}
.favorite-place strong{font-size:14px}.favorite-place button{margin:0}

.share-place-action{width:100%;margin:7px 0 0!important;background:#edf4fb!important;color:#174b78!important;border:1px solid #cbdced!important;text-align:center!important;box-shadow:none!important}.share-place-action:hover{background:#dcecfb!important}

/* Restored original campus map layout and useful opening view */
#map {
  width: 100% !important;
  height: 560px !important;
  min-height: 500px !important;
  max-height: none !important;
  display: block !important;
  position: relative !important;
  z-index: 1;
}

#campusDirectorySection, .location-directory, #locationDirectory {
  display: block;
}



/* Keep the two-column desktop layout, but never force it onto narrow phones. */



/* Layout correction only: restore the campus map to the right column.
   Keep all existing location data, filters, markers, and features unchanged. */
@media (min-width: 761px) {
  main {
    width: min(1440px, calc(100% - 28px)) !important;
    grid-template-columns: minmax(280px, .78fr) minmax(0, 1.7fr) !important;
    gap: 14px !important;
    align-items: start !important;
  }
  main > section:nth-child(1),
  main > section:nth-child(2),
  main > section:nth-child(3),
  main > section:nth-child(5) {
    grid-column: 1 !important;
    grid-row: auto !important;
  }
  main > section:nth-child(4) {
    grid-column: 2 !important;
    grid-row: 1 / span 5 !important;
    min-width: 0 !important;
  }
  #map {
    width: 100% !important;
    height: 650px !important;
    min-height: 520px !important;
  }
}

</style>


<style id="bowen-map-size-restore">
/* Restore a spacious campus map on desktop and keep it usable on phones. */
#map {
  height: 650px !important;
  min-height: 520px !important;
  width: 100%;
}

</style>


<style id="bowen-responsive-layout-fix">
  /* Desktop/tablet: controls on the left, map and navigation on the right. */
  @media (min-width: 761px) {
    main {
      width: min(1440px, calc(100% - 28px));
      grid-template-columns: minmax(280px, .78fr) minmax(0, 1.7fr);
      align-items: start;
    }
    main > section:nth-child(1),
    main > section:nth-child(2),
    main > section:nth-child(3),
    main > section:nth-child(5) { grid-column: 1; grid-row: auto; }
    main > section:nth-child(4) { grid-column: 2; grid-row: 1 / span 5; min-width: 0; }
    #map { width: 100%; height: 650px; min-height: 520px; }
  }
  /* Phones: stack every panel at full width; prevent the squeezed sidebar seen in the screenshot. */
  @media (max-width: 760px) {
    main {
      display: grid;
      width: calc(100% - 20px);
      margin: 12px auto 24px;
      grid-template-columns: minmax(0, 1fr) !important;
      gap: 12px;
    }
    main > section,
    main > section:nth-child(n) {
      grid-column: 1 !important;
      grid-row: auto !important;
      width: 100%;
      min-width: 0;
      padding: 15px;
    }
    header { padding: 18px 16px; }
    header h1 { font-size: 25px; }
    #map {
      width: 100% !important;
      height: min(62vh, 480px) !important;
      min-height: 340px !important;
      max-height: 480px !important;
    }
    #locationDirectory, .location-directory {
      grid-template-columns: minmax(0, 1fr) !important;
    }
    .route-summary { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    input, button { max-width: 100%; }
    .campus-place-marker .place-tag { font-size: 10px; padding: 3px 6px; }
  }

/* Compact map-layer picker and live user character marker. */
.leaflet-control-layers {
  border: 1px solid #cbd8e6 !important;
  border-radius: 10px !important;
  box-shadow: 0 3px 12px rgba(7,24,43,.16) !important;
}
.leaflet-control-layers-toggle {
  width: 34px !important;
  height: 34px !important;
  background-size: 19px 19px !important;
}
.leaflet-control-layers-expanded {
  padding: 7px 9px !important;
  font-size: 12px !important;
  line-height: 1.35 !important;
  max-width: 155px;
}
.user-character-marker {
  background: transparent;
  border: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  filter: drop-shadow(0 2px 3px rgba(0,0,0,.35));
  font-size: 30px;
}
@media (max-width: 760px) {
  .leaflet-control-layers-expanded { max-width: 145px; font-size: 11px !important; }
  .leaflet-control-layers-toggle { width: 32px !important; height: 32px !important; }
}

</style>

</head>
<body>

    <header>
        <h1>Bowen Campus Navigator</h1>
        <p>Find your way around Bowen University</p>
    </header>

    <main>
        <section>
            <h2>Find a Location</h2>
<input
    type="text"
    id="search"
    placeholder="Search for a building..."
>
<button onclick="searchLocation()">Search</button>

</section>
<section id="campusDirectorySection">
    <h2>Campus Location Directory</h2>
    <details open>
        <summary>Browse all campus locations</summary>
        <p>Select a category to narrow down places. Filters also update the map pins.</p>
        <div id="categoryFilters" class="category-filters" aria-label="Filter campus places"></div>
        <div id="locationDirectory" class="location-directory" aria-live="polite"><p>Loading campus locations…</p></div>
    </details>
</section>
<section id="favoritesSection">
    <h2>⭐ Favourite Places</h2>
    <p>Save the places you visit most often for quick access. Your favourites stay saved on this device.</p>
    <div id="favoriteDirectory" class="location-directory"><p>No favourites yet. Tap the ☆ button beside a place to save it.</p></div>
</section>
<section>
    <h2>Campus Map</h2>
    
<div class="location-controls">
    <button onclick="showMyLocation()">
        📍 Show My Location
    </button>
    <p id="locationStatus">Your location has not been detected yet.</p>
</div>
    <div id="map"></div>
    
<div id="navigationDashboard">
    <h2>🧭 Walking Navigation</h2>
    <div id="routeSummary" class="route-summary" aria-live="polite">Choose a start and destination, then tap Find Route.</div>
    <div class="route-summary" id="liveRouteMetrics" aria-live="polite"><div class="route-stat"><strong>—</strong><span>Remaining distance</span></div><div class="route-stat"><strong>—</strong><span>Approx. time left</span></div><div class="route-stat"><strong>Not started</strong><span>Navigation status</span></div></div>

    <p id="currentInstruction">
        Find a route to begin navigation.
    </p>
    <div class="live-navigation-controls">
        <button type="button" id="liveNavigationButton" onclick="startLiveNavigation()">▶️ Start Live Navigation</button>
        <span id="liveNavigationStatus" role="status">Live navigation is off.</span>
    </div>

    <div class="progress-track">
        <div id="routeProgress"></div>
    </div>

    <p id="progressText">0 steps completed</p>
</div>
<div id="directions">
    <h2>Walking Directions</h2>
    
<details id="voiceControls">
    <summary>Voice navigation options</summary>
    <div class="voice-buttons">
        <button type="button" onclick="speakDirections()">🔊 Read Directions</button>
        <button type="button" onclick="toggleTurnAnnouncements()">🧭 Start Turn Announcements</button>
        <button type="button" onclick="testTurnAnnouncement()">🧪 Test Turn Announcement</button>
        <button type="button" onclick="simulateNextTurn()">▶️ Simulate Next Turn</button>
        <button type="button" onclick="resetNavigation()">🔄 Reset Navigation</button>
        <button type="button" onclick="stopSpeaking()">⏹ Stop Voice</button>
    </div>
    <p id="voiceStatus">Voice navigation is ready.</p>
</details>
    <p>Enter a campus place or use your GPS location as the start. GPS works best outdoors; allow location access when prompted. Walking routes depend on mapped paths and may not reflect campus-only shortcuts.</p>
    <ol id="stepsList"></ol>
</div>

</section>
        <section>
            <h2>Get Directions</h2>

            <input
                type="text"
                id="start"
                placeholder="Starting point"
            >
            <button type="button" onclick="useMyLocationAsStart()">📍 Use My Location as Start</button>

            <input
                type="text"
                id="destination"
                placeholder="Destination"
            >

            <button type="button" onclick="findRoute()">Find Route</button>
        </section>
    </main>

    <footer>
        <p>Bowen Campus Navigator | Student Project</p>
    </footer>
    
<!-- Load the Leaflet map library -->
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>
    // Create the map, centred on the Bowen University area
    const map = L.map('map').setView([7.6225, 4.2025], 15.5);

    // OpenTopoMap is the confirmed-working default street/topographic layer.
    // Satellite imagery is the second option; remove providers that failed in testing.
    const streetLayer = L.tileLayer('https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png', {
        attribution: 'Map data: &copy; OpenStreetMap contributors, SRTM | Map style: &copy; OpenTopoMap',
        subdomains: 'abc', maxNativeZoom: 17, maxZoom: 19, crossOrigin: true
    });
    const satelliteLayer = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
        attribution: 'Tiles &copy; Esri and its contributors', maxZoom: 19, crossOrigin: true
    });
    streetLayer.addTo(map);
    L.control.layers({
        'Street map': streetLayer,
        'Satellite imagery': satelliteLayer
    }, {}, { position: 'topright', collapsed: true }).addTo(map);
    // Recalculate map layout after the page has rendered.
    setTimeout(() => {
        map.invalidateSize(true);
        map.setView([7.6225, 4.2025], 15.5);
    }, 400);
    window.addEventListener('resize', () => map.invalidateSize());
const locations = [
    {
        name: "Bowen University",
        keywords: ["bowen", "university", "campus"],
        coordinates: [7.636, 4.187],
        verified: false,
        status: "Unverified example"
    },
    {
        name: "Library",
        keywords: ["library", "books", "university library"],
        coordinates: [7.619185245843333, 4.201075628835296],
        verified: true,
        status: "Verified against Google Maps"
    },
    {
        name: "BUPAF",
        keywords: ["bupaf", "cafeteria", "food", "canteen"],
        coordinates: [7.625992407347226, 4.192324870825788],
        verified: true,
        status: "Verified against Google Maps"
    },
    {
    name: "Blessed",
    keywords: ["blessed", "cafeteria", "food", "canteen"],
    coordinates: [7.623157409468439, 4.205357238683804],
    verified: true,
    status: "Verified against Google Maps"
},
{
    name: "Divine",
    keywords: ["divine", "cafeteria", "food", "canteen"],
    coordinates: [7.640646319259593, 4.177091466455848],
    verified: true,
    status: "Verified against Google Maps"
},
{
    name: "Y2K",
    keywords: ["y2k", "cafeteria", "food", "canteen"],
    coordinates: [7.622901490969572, 4.205354051177736],
    verified: true,
    status: "Verified against Google Maps"
},
{
    name: "BBSF (God's Grace)",
    keywords: ["bbsf", "gods grace", "god's grace", "cafeteria", "food"],
    coordinates: [7.619732108544005, 4.205853376252425],
    verified: true,
    status: "Verified against Google Maps"
},
{
    name: "Christoy",
    keywords: ["christoy", "cafeteria", "food", "canteen"],
    coordinates: [7.618228087300565, 4.2024793420071385],
    verified: true,
    status: "Verified against Google Maps"
},
{
    name: "Tito",
    keywords: ["tito", "cafeteria", "food", "canteen"],
    coordinates: [7.620191945538478, 4.205804662260178],
    verified: true,
    status: "Verified against Google Maps"
},
{
    name: "Kemi Bee",
    keywords: ["kemi bee", "kemi", "bee", "cafeteria", "cafe", "food", "canteen"],
    coordinates: [7.624805973027299, 4.193300724263698],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "Froza",
    keywords: ["froza", "cafeteria", "cafe", "food", "canteen"],
    coordinates: [7.623907401323662, 4.191964984269317],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
// Hostels: coordinates supplied by the user. Check each pin on the map.
{
    name: "Gamaliel Onosode Hall",
    keywords: ["gamaliel onosode hall", "gamaliel", "onosode", "300 bed new male block", "300 bed", "male hostel"],
    coordinates: [7.624290979778662, 4.206401071164704],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "The Automated Hostel",
    keywords: ["automated", "automated hostel", "the automated hostel"],
    coordinates: [7.6175896336764435, 4.206553950048543],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "UPE 1",
    keywords: ["upe 1", "upe1", "upe one"],
    coordinates: [7.62350938220385, 4.192421442272156],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "UPE 2",
    keywords: ["upe 2", "upe2", "upe two"],
    coordinates: [7.622945712397584, 4.192153257670591],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "UPE 3",
    keywords: ["upe 3", "upe3", "upe three"],
    coordinates: [7.622472512609146, 4.192024457670592],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "SB Complex",
    keywords: ["sb complex", "sb", "female storey building", "female hostel"],
    coordinates: [7.627832215637128, 4.19197524421683],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "Sadler Hall",
    keywords: ["sadler", "sadler hall"],
    coordinates: [7.624278937765738, 4.193029301435762],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "Hostel Blocks A-H Compound",
    keywords: ["blocks a-h", "block a", "block b", "block c", "block d", "block e", "block f", "block g", "block h", "hostel block a", "hostel block b", "hostel block c", "hostel block d", "hostel block e", "hostel block f", "hostel block g", "hostel block h", "a-h blocks"],
    coordinates: [7.6273683134393595, 4.192569648162018],
    verified: false,
    status: "Shared compound coordinates supplied by user"
},
{
    name: "NH Hostel",
    keywords: ["nh", "nh hostel"],
    coordinates: [7.618123188196046, 4.203670620241944],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "Mark Hostel",
    keywords: ["mark hostel", "mark", "hostel mark"],
    coordinates: [7.623938732355279, 4.203948924123046],
    verified: true,
    status: "Location pin confirmed by the user"
},
// Departments: coordinates supplied by the user; pins have not been independently checked.
{
    name: "COCCS",
    keywords: ["coccs", "college of computing", "computing and communication sciences"],
    coordinates: [7.621821770833657, 4.204062143224845],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "COAES",
    keywords: ["coaes"],
    coordinates: [7.6222485974603185, 4.203785649380018],
    verified: false,
    status: "Latest COAES coordinate supplied by user; previous pin cancelled"
},
{
    name: "COHES",
    keywords: ["cohes"],
    coordinates: [7.618829528310079, 4.207196697830668],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "COLAW",
    keywords: ["colaw", "law"],
    coordinates: [7.621114166217848, 4.205521336896591],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
{
    name: "COMSS - Pin 1",
    keywords: ["comss", "comss pin 1", "social sciences pin 1"],
    coordinates: [7.621440881704034, 4.202305223984429],
    verified: false,
    status: "One of two COMSS coordinates supplied by user"
},
{
    name: "COMSS - Pin 2",
    keywords: ["comss", "comss pin 2", "social sciences pin 2"],
    coordinates: [7.621410939738262, 4.201808761213896],
    verified: false,
    status: "One of two COMSS coordinates supplied by user"
},
{
    name: "COLBS",
    keywords: ["colbs", "biological sciences"],
    coordinates: [7.62555845739183, 4.191810439130174],
    verified: false,
    status: "Coordinates supplied by user; pin not independently checked"
},
// New locations confirmed by the user.
{
    name: "Senate Building",
    keywords: ["senate building", "senate", "administration senate"],
    coordinates: [7.621930838226937, 4.200794646555657],
    verified: true,
    status: "Pin confirmed by user"
},
{
    name: "Chapel",
    keywords: ["chapel", "church", "worship"],
    coordinates: [7.620030579135905, 4.202383261712543],
    verified: true,
    status: "Pin confirmed by user"
},
{
    name: "University Clinic / Health Centre",
    keywords: ["clinic", "university clinic", "health centre", "health center", "medical centre", "medical center"],
    coordinates: [7.625689439303084, 4.190801883736963],
    verified: true,
    status: "Pin confirmed by user"
},
{
    name: "Field / Sports Complex",
    keywords: ["field", "sports complex", "sports field", "basketball", "basketball court", "football field", "sports"],
    coordinates: [7.62476428451875, 4.192502404131415],
    verified: true,
    status: "Pin confirmed by user; covers the field, basketball court and sports facilities"
},
{
    name: "Administrative Building",
    keywords: ["administrative building", "admin building", "administration building", "admin"],
    coordinates: [7.62352197395719, 4.189505875020167],
    verified: true,
    status: "Pin confirmed by user"
},
{
    name: "ATM / Bank",
    keywords: ["atm", "bank", "atm bank", "cash machine"],
    coordinates: [7.622548961357737, 4.1893932222495565],
    verified: true,
    status: "Pin confirmed by user"
},
{
    name: "CBT Centre",
    keywords: ["cbt", "cbt centre", "cbt center", "computer based test", "computer-based test"],
    coordinates: [7.625473156498325, 4.191480698751395],
    verified: true,
    status: "Pin confirmed by user"
},
];
function getPlaceMarkerStyle(location) {
    const name = location.name.toLowerCase();
    if (/hostel|hall|upe|sadler|gamaliel|nh hostel|sb complex|blocks a/.test(name)) return { icon: '🛏️', kind: 'hostel' };
    if (/cafeteria|bupaf|blessed|divine|y2k|bbsf|christoy|tito|kemi bee|froza/.test(name)) return { icon: '🍽️', kind: 'food' };
    if (/library/.test(name)) return { icon: '📚', kind: 'academic' };
    if (/cocc|coaes|cohes|colaw|colbs|comss|department|cbt/.test(name)) return { icon: '🎓', kind: 'academic' };
    if (/chapel/.test(name)) return { icon: '⛪', kind: 'facility' };
    if (/clinic|health/.test(name)) return { icon: '🏥', kind: 'facility' };
    if (/field|sports/.test(name)) return { icon: '🏟️', kind: 'facility' };
    if (/atm|bank/.test(name)) return { icon: '🏧', kind: 'facility' };
    if (/senate|administrative/.test(name)) return { icon: '🏛️', kind: 'facility' };
    if (/bowen university/.test(name)) return { icon: '🏫', kind: 'academic' };
    return { icon: '📍', kind: 'facility' };
}

const FAVORITES_STORAGE_KEY = 'bowenCampusNavigatorFavorites';
let favoriteNames = new Set();
try {
    const savedFavorites = JSON.parse(localStorage.getItem(FAVORITES_STORAGE_KEY) || '[]');
    if (Array.isArray(savedFavorites)) favoriteNames = new Set(savedFavorites);
} catch (error) { console.warn('Could not load saved favourites:', error); }

locations.forEach(function(location) {
    const markerStyle = getPlaceMarkerStyle(location);
    const placeIcon = L.divIcon({
        className: 'campus-place-marker ' + markerStyle.kind,
        html: '<span class="place-tag"><span class="place-symbol">' + markerStyle.icon + '</span><span>' + location.name + '</span></span>',
        // Give the named label a real footprint so Leaflet does not clip it.
        iconSize: [220, 36],
        iconAnchor: [110, 18]
    });
    location.marker = L.marker(location.coordinates, { icon: placeIcon, title: location.name, alt: location.name })
        .addTo(map)
        .bindPopup(buildPlaceInfoCard(location), { maxWidth: 270 });
});

function getPlaceDescription(location) {
    const category = getLocationCategory(location);
    const descriptions = {
        'Hostels': 'Student accommodation at Bowen University. Tap below to get walking directions.',
        'Academics': 'An academic facility on campus. Tap below to get walking directions.',
        'Cafeterias': 'A place to get food and refreshments on campus. Tap below for directions.',
        'Study': 'A campus study and learning resource. Tap below for directions.',
        'Health': 'A campus health facility. Tap below to get directions.',
        'Sports': 'Sports and recreation area on campus. Tap below for directions.',
        'Banking': 'A banking or cash access point on campus. Tap below for directions.',
        'Buildings': 'A university building on campus. Tap below to get walking directions.'
    };
    return descriptions[category] || 'A place at Bowen University. Tap below to get walking directions.';
}

function buildPlaceInfoCard(location) {
    const style = getPlaceMarkerStyle(location);
    const category = getLocationCategory(location);
    return '<div class="place-info-card">' +
        '<div class="place-info-head"><span class="place-info-icon">' + style.icon + '</span>' +
        '<div><div class="place-info-title">' + location.name + '</div>' +
        '<div class="place-info-category">' + category + ' · Bowen University</div></div></div>' +
        '<div class="place-info-description">' + getPlaceDescription(location) + '</div>' +
        '<button type="button" class="favorite-toggle ' + (favoriteNames.has(location.name) ? 'is-favorite' : '') + '" onclick="toggleFavorite(' + JSON.stringify(location.name).replace(/</g, '\u003c') + ')">' + (favoriteNames.has(location.name) ? '★ Saved to Favourites' : '☆ Add to Favourites') + '</button>' +
        '</div>';
}

async function getDirectionsToPlace(placeName) {
    const destinationInput = document.getElementById('destination');
    const startInput = document.getElementById('start');
    const directionsSection = startInput.closest('section');
    const place = locations.find(function(item) { return item.name === placeName; });
    if (!place) {
        alert('Sorry, that destination could not be found. Please choose it again from the directory.');
        return;
    }

    destinationInput.value = place.name;
    map.closePopup();
    directionsSection.scrollIntoView({ behavior: 'smooth', block: 'start' });

    // If the student already selected a starting point, calculate immediately.
    if (startInput.value.trim()) {
        startInput.focus({ preventScroll: true });
        await findRoute();
        return;
    }

    // Otherwise request GPS and automatically calculate the route on success.
    const status = document.getElementById('locationStatus');
    if (!navigator.geolocation) {
        startInput.focus({ preventScroll: true });
        alert('Location access is unavailable. Enter your starting building in the Starting point box, then tap Find Route.');
        return;
    }
    if (status) status.textContent = 'Getting your location to route to ' + place.name + '…';
    startInput.value = 'My current location';
    navigator.geolocation.getCurrentPosition(async function(position) {
        window.currentUserCoordinates = [position.coords.latitude, position.coords.longitude];
        if (status) status.textContent = 'Location found. Calculating your walking route…';
        await findRoute();
    }, function(error) {
        startInput.value = '';
        if (status) status.textContent = 'GPS location was not available.';
        alert('Could not access your location. Allow location access in Chrome, or enter your starting building manually and tap Find Route.');
        startInput.focus({ preventScroll: true });
    }, { enableHighAccuracy: true, timeout: 12000, maximumAge: 10000 });
}
// Explicitly expose this handler for buttons inside Leaflet popup content.
window.getDirectionsToPlace = getDirectionsToPlace;

// Share a campus place without exposing raw map coordinates.
async function sharePlace(placeName) {
    const place = locations.find(function(item) { return item.name === placeName; });
    if (!place) return;
    const shareText = place.name + ' — Bowen University Campus Navigator';
    const shareData = { title: place.name + ' | Bowen Campus Navigator', text: shareText };
    try {
        if (navigator.share) {
            await navigator.share(shareData);
            showShareNotice('Place shared successfully.');
            return;
        }
        if (navigator.clipboard && window.isSecureContext) {
            await navigator.clipboard.writeText(shareText);
            showShareNotice('Place details copied. You can paste them into a message.');
            return;
        }
        window.prompt('Copy this place name to share it:', shareText);
    } catch (error) {
        if (error && error.name === 'AbortError') return;
        try {
            if (navigator.clipboard && window.isSecureContext) {
                await navigator.clipboard.writeText(shareText);
                showShareNotice('Place details copied.');
            } else {
                window.prompt('Copy this place name to share it:', shareText);
            }
        } catch (copyError) {
            window.prompt('Copy this place name to share it:', shareText);
        }
    }
}

function showShareNotice(message) {
    let notice = document.getElementById('shareNotice');
    if (!notice) {
        notice = document.createElement('div');
        notice.id = 'shareNotice';
        notice.setAttribute('role', 'status');
        notice.style.cssText = 'position:fixed;left:50%;bottom:22px;transform:translateX(-50%);z-index:9999;max-width:calc(100% - 28px);padding:11px 16px;border-radius:12px;background:#102f46;color:#fff;box-shadow:0 8px 24px #07182b35;font:600 14px/1.4 system-ui,sans-serif;text-align:center;';
        document.body.appendChild(notice);
    }
    notice.textContent = message;
    notice.hidden = false;
    if (showShareNotice.hideTimer) clearTimeout(showShareNotice.hideTimer);
    showShareNotice.hideTimer = setTimeout(function() { notice.hidden = true; }, 2600);
}

// Build category filters for both the directory and the map markers.
function getLocationCategory(location) {
    const name = location.name.toLowerCase();
    const keywords = (location.keywords || []).join(' ').toLowerCase();
    const text = name + ' ' + keywords;
    if (/cafeteria|canteen|food|bupaf|blessed|divine|y2k|bbsf|christoy|tito|kemi bee|froza/.test(text)) return 'Cafeterias';
    if (/hostel|gamaliel|onosode|upe|sadler|nh hostel|sb complex|blocks a/.test(text)) return 'Hostels';
    if (/library/.test(text)) return 'Study';
    if (/cocc|coaes|cohes|colaw|colbs|comss|department|cbt/.test(text)) return 'Academics';
    if (/clinic|health/.test(text)) return 'Health';
    if (/field|sports/.test(text)) return 'Sports';
    if (/atm|bank/.test(text)) return 'Banking';
    if (/chapel|senate|administrative|building/.test(text)) return 'Buildings';
    return 'Other';
}

let activeLocationFilter = 'All';
function applyLocationFilter(filter) {
    activeLocationFilter = filter;
    document.querySelectorAll('#categoryFilters button').forEach(function(button) {
        const active = button.dataset.category === filter;
        button.classList.toggle('active', active);
        button.setAttribute('aria-pressed', active ? 'true' : 'false');
    });
    locations.forEach(function(location) {
        const visible = filter === 'All' || getLocationCategory(location) === filter;
        if (location.marker) {
            if (visible && !map.hasLayer(location.marker)) location.marker.addTo(map);
            if (!visible && map.hasLayer(location.marker)) map.removeLayer(location.marker);
        }
        if (location.directoryCard) location.directoryCard.hidden = !visible;
    });
}

function saveFavoriteNames() {
    try { localStorage.setItem(FAVORITES_STORAGE_KEY, JSON.stringify(Array.from(favoriteNames))); }
    catch (error) { alert('Your browser could not save favourites. Check its site storage settings.'); }
}

function toggleFavorite(placeName) {
    if (favoriteNames.has(placeName)) favoriteNames.delete(placeName);
    else favoriteNames.add(placeName);
    saveFavoriteNames();
    renderFavorites();
    renderLocationDirectory();
    if (map && map._popup && map._popup.isOpen()) {
        const place = locations.find(function(item) { return item.name === placeName; });
        if (place) map._popup.setContent(buildPlaceInfoCard(place));
    }
}

function showFavoriteOnMap(placeName) {
    const place = locations.find(function(item) { return item.name === placeName; });
    if (!place) return;
    applyLocationFilter('All');
    map.setView(place.coordinates, 18);
    L.popup({ maxWidth: 270 }).setLatLng(place.coordinates).setContent(buildPlaceInfoCard(place)).openOn(map);
    document.getElementById('map').scrollIntoView({ behavior: 'smooth', block: 'start' });
}

function renderFavorites() {
    const container = document.getElementById('favoriteDirectory');
    if (!container) return;
    container.innerHTML = '';
    const saved = locations.filter(function(place) { return favoriteNames.has(place.name); });
    if (!saved.length) {
        const empty = document.createElement('p');
        empty.textContent = 'No favourites yet. Tap the ☆ button beside a place to save it.';
        container.appendChild(empty);
        return;
    }
    saved.forEach(function(place) {
        const row = document.createElement('div');
        row.className = 'favorite-place';
        const name = document.createElement('strong');
        name.textContent = '⭐ ' + place.name;
        const open = document.createElement('button');
        open.type = 'button'; open.textContent = 'Show';
        open.addEventListener('click', function() { showFavoriteOnMap(place.name); });
        const remove = document.createElement('button');
        remove.type = 'button'; remove.className = 'favorite-toggle is-favorite';
        remove.textContent = '★'; remove.setAttribute('aria-label', 'Remove ' + place.name + ' from favourites');
        remove.addEventListener('click', function() { toggleFavorite(place.name); });
        row.append(name, open, remove);
        container.appendChild(row);
    });
}

function renderLocationDirectory() {
    const directory = document.getElementById('locationDirectory');
    const filters = document.getElementById('categoryFilters');
    if (!directory) return;
    directory.innerHTML = '';
    if (filters) filters.innerHTML = '';
    if (!Array.isArray(locations) || locations.length === 0) {
        directory.innerHTML = '<p>Campus locations are temporarily unavailable. Please reload the page.</p>';
        return;
    }
    const categories = ['All', 'Hostels', 'Academics', 'Cafeterias', 'Study', 'Health', 'Sports', 'Banking', 'Buildings', 'Other'];
    categories.forEach(function(categoryName) {
        const filterButton = document.createElement('button');
        filterButton.type = 'button';
        filterButton.textContent = categoryName;
        filterButton.dataset.category = categoryName;
        filterButton.addEventListener('click', function() { applyLocationFilter(categoryName); });
        if (filters) filters.appendChild(filterButton);
    });

    locations.forEach(function(location) {
        const card = document.createElement('div');
        card.className = 'location-card';
        location.directoryCard = card;
        const title = document.createElement('h3');
        title.textContent = location.name;
        const category = document.createElement('p');
        category.textContent = getLocationCategory(location);
        const button = document.createElement('button');
        button.type = 'button';
        button.textContent = 'Show on map';
        button.addEventListener('click', function() {
            applyLocationFilter('All');
            map.setView(location.coordinates, 18);
            L.popup({ maxWidth: 270 }).setLatLng(location.coordinates).setContent(buildPlaceInfoCard(location)).openOn(map);
            document.getElementById('search').value = location.name;
            focusMapOnResult();
        });
        const favoriteButton = document.createElement('button');
        favoriteButton.type = 'button';
        favoriteButton.className = 'favorite-toggle' + (favoriteNames.has(location.name) ? ' is-favorite' : '');
        favoriteButton.textContent = favoriteNames.has(location.name) ? '★ Saved' : '☆ Save';
        favoriteButton.setAttribute('aria-label', (favoriteNames.has(location.name) ? 'Remove ' : 'Add ') + location.name + (favoriteNames.has(location.name) ? ' from' : ' to') + ' favourites');
        favoriteButton.addEventListener('click', function() { toggleFavorite(location.name); });
        card.appendChild(title);
        card.appendChild(category);
        card.appendChild(button);
        card.appendChild(favoriteButton);
        directory.appendChild(card);
    });
    if (filters) applyLocationFilter('All');
    else locations.forEach(function(location) { if (location.directoryCard) location.directoryCard.hidden = false; });
}

try {
    renderLocationDirectory();
    renderFavorites();
} catch (directoryError) {
    console.error('Campus directory could not be rendered:', directoryError);
    const directory = document.getElementById('locationDirectory');
    if (directory) directory.textContent = 'The campus directory could not load. Please refresh the page.';
}
function searchLocation() {
    const search = document.getElementById('search').value.toLowerCase().trim();

    if (!search) {
        alert('Enter a location name first.');
        return;
    }

    const cafeterias = locations.filter(function(place) {
        return place.name !== 'Library' &&
            place.name !== 'Bowen University' &&
            place.keywords.includes('cafeteria');
    });

    if (['cafeteria', 'cafeterias', 'food', 'canteen'].includes(search)) {
        const bounds = L.latLngBounds(cafeterias.map(function(place) {
            return place.coordinates;
        }));
        map.fitBounds(bounds, { padding: [35, 35] });
        focusMapOnResult();
        alert('Cafeterias on the map: ' + cafeterias.map(function(place) {
            return place.name;
        }).join(', ') + '. Select a specific name to zoom in.');
        return;
    }

    const exact = locations.find(function(place) {
        return place.name.toLowerCase() === search ||
            place.keywords.some(function(keyword) {
                return keyword.toLowerCase() === search;
            });
    });
    const matches = locations.filter(function(place) {
        return place.name.toLowerCase().includes(search) ||
            place.keywords.some(function(keyword) {
                return keyword.toLowerCase().includes(search);
            });
    });
    const location = exact || (matches.length === 1 ? matches[0] : null);

    if (location) {
        map.setView(location.coordinates, 18);
        L.popup().setLatLng(location.coordinates)
            .setContent(buildPlaceInfoCard(location)).openOn(map);
        focusMapOnResult();
    } else if (matches.length > 1) {
        alert('More than one location matches. Enter a specific name: ' +
            matches.map(function(place) { return place.name; }).join(', '));
    } else {
        alert('Location not found. Try Library, a cafeteria, a hostel, or a department such as COAES, COLBS, COHES, COLAW, or COMSS Pin 1 / COMSS Pin 2.');
    }
}
let routeLine = null;
let routeStartMarker = null;
let routeDestinationMarker = null;
let offRouteFixCount = 0;
let lastRerouteAt = 0;
let rerouteInProgress = false;

async function findRoute() {
    const startText = document.getElementById('start')
        .value.toLowerCase().trim();

    const destinationText = document.getElementById('destination')
        .value.toLowerCase().trim();

    function findPlace(text) {
        if (!text) return null;

        const exact = locations.find(function(place) {
            return place.name.toLowerCase() === text ||
                place.keywords.some(function(word) {
                    return word.toLowerCase() === text;
                });
        });
        if (exact) return exact;

        const matches = locations.filter(function(place) {
            return place.name.toLowerCase().includes(text);
        });
        return matches.length === 1 ? matches[0] : null;
    }

    const useCurrentLocation = startText === 'my current location';
    const startLocation = useCurrentLocation ? null : findPlace(startText);
    const destinationLocation = findPlace(destinationText);

    if ((!startLocation && !useCurrentLocation) || !destinationLocation) {
        alert('Enter a specific location name. For food, use a cafeteria name. For hostels, try UPE 1, UPE 2, UPE 3, Sadler Hall, NH Hostel, SB Complex, or Gamaliel Onosode Hall.');
        return;
    }

    if (startLocation && startLocation === destinationLocation) {
        alert('Choose two different locations.');
        return;
    }

    if (useCurrentLocation && !window.currentUserCoordinates) {
        alert('Tap "Use My Location as Start" and allow location access first.');
        return;
    }

    const start = useCurrentLocation
        ? window.currentUserCoordinates
        : startLocation.coordinates;
    const end = destinationLocation.coordinates;

    const url =
        'https://routing.openstreetmap.de/routed-foot/route/v1/foot/' +
        start[1] + ',' + start[0] + ';' +
        end[1] + ',' + end[0] +
        '?overview=full&geometries=geojson&steps=true';

    try {
        const response = await fetch(url);

        if (!response.ok) {
            throw new Error('The routing service is unavailable.');
        }

        const data = await response.json();

        if (data.code !== 'Ok' || !data.routes.length) {
            throw new Error('No walking route was found.');
        }

        const route = data.routes[0];
        window.currentRouteDestination = destinationLocation;
        window.currentRouteDestinationName = destinationLocation.name;
        const routeSummary = document.getElementById('routeSummary');
        const routeDistanceKm = (route.distance / 1000).toFixed(2);
        const routeMinutes = Math.max(1, Math.round(route.duration / 60));
        window.currentRouteDistanceMetres = route.distance;
        routeSummary.innerHTML =
            '<div class="route-stat"><strong>' + routeDistanceKm + ' km</strong><span>Walking distance</span></div>' +
            '<div class="route-stat"><strong>' + routeMinutes + ' min</strong><span>Estimated walk</span></div>' +
            '<div class="route-stat"><strong>' + route.legs.reduce(function(total, leg) { return total + leg.steps.length; }, 0) + '</strong><span>Route steps</span></div>' +
            '<div class="route-note">Estimates may vary. Follow campus signs and use the route only where paths are accessible.</div>';
        const stepsList = document.getElementById('stepsList');
stepsList.innerHTML = '';

route.legs.forEach(function(leg) {
    window.currentRouteSteps = route.legs.flatMap(function(leg) {
    return leg.steps;
});

lastAnnouncedStep = -1;
nextStepToAnnounce = 0;
    leg.steps.forEach(function(step) {
        const item = document.createElement('li');

        const maneuver = step.maneuver;
        const type = maneuver.type;
        const modifier = maneuver.modifier || '';

        let icon = '⬆️';

        if (type === 'arrive') {
            icon = '🏁';
        } else if (modifier.includes('left')) {
            icon = '⬅️';
        } else if (modifier.includes('right')) {
            icon = '➡️';
        } else if (
            modifier === 'straight' ||
            type === 'depart' ||
            type === 'continue'
        ) {
            icon = '⬆️';
        } else if (modifier.includes('uturn')) {
            icon = '↩️';
        }

        const instruction = maneuver.instruction ||
            type.replace(/_/g, ' ') +
            (modifier ? ' ' + modifier.replace(/_/g, ' ') : '');

        const distance = step.distance >= 1000
            ? (step.distance / 1000).toFixed(2) + ' km'
            : Math.round(step.distance) + ' m';

        const iconSpan = document.createElement('span');
        iconSpan.textContent = icon + ' ';
        iconSpan.style.fontSize = '22px';
        iconSpan.style.marginRight = '8px';

        item.appendChild(iconSpan);
        item.appendChild(document.createTextNode(
            instruction + ' — ' + distance
        ));

        stepsList.appendChild(item);
    });
});
        const routeCoordinates = route.geometry.coordinates.map(function(point) {
            return [point[1], point[0]];
        });

        if (routeLine) map.removeLayer(routeLine);
        if (routeStartMarker) map.removeLayer(routeStartMarker);
        if (routeDestinationMarker) map.removeLayer(routeDestinationMarker);

        routeLine = L.polyline(routeCoordinates, {
            color: '#1677ff',
            weight: 6,
            opacity: 0.88
        }).addTo(map);
        routeStartMarker = L.marker(start).addTo(map).bindPopup('🚶 Start');
        routeDestinationMarker = L.marker(end).addTo(map).bindPopup('🏁 ' + destinationLocation.name);

        map.fitBounds(routeLine.getBounds(), {
            padding: [40, 40]
        });

        document.getElementById('currentInstruction').textContent =
            'Route ready: start walking and follow the instructions below.';
        document.getElementById('progressText').textContent =
            '0 of ' + window.currentRouteSteps.length + ' steps completed';
        document.getElementById('routeProgress').style.width = '0%';
        // Bring the map into view as soon as a route is found.
        focusMapOnResult();
        if (routeStartMarker) routeStartMarker.openPopup();

        document.getElementById('voiceStatus').textContent =
            'Route ready. Tap Start Live Navigation; spoken guidance begins when GPS detects movement.';
    } catch (error) {
        alert(
            'Could not get a walking route. Check your internet connection, ' +
            'or the routing service may not have a mapped path between these locations.'
        );
        console.error(error);
    }
}


function focusMapOnResult() {
    const mapElement = document.getElementById('map');
    if (!mapElement) return;
    mapElement.scrollIntoView({ behavior: 'smooth', block: 'center' });
    window.setTimeout(function() {
        if (typeof map !== 'undefined' && map && typeof map.invalidateSize === 'function') {
            map.invalidateSize(true);
        }
    }, 350);
}

function makeUserCharacterIcon() {
    return L.divIcon({
        className: 'user-character-marker',
        html: '<span aria-label="Your live position">🚶</span>',
        iconSize: [38, 38],
        iconAnchor: [19, 19]
    });
}

function updateUserCharacterMarker(latitude, longitude) {
    const position = [latitude, longitude];
    if (myLocationMarker) {
        myLocationMarker.setLatLng(position);
        if (!map.hasLayer(myLocationMarker)) myLocationMarker.addTo(map);
    } else {
        myLocationMarker = L.marker(position, {
            icon: makeUserCharacterIcon(),
            zIndexOffset: 1200,
            title: 'Your live position'
        }).addTo(map);
    }
}

let myLocationMarker;
window.currentUserCoordinates = null;
let watchingLocation = false;
let locationWatchId = null;
let navigationMovementOrigin = null;
let navigationMovementDetected = false;


function useMyLocationAsStart() {
    const status = document.getElementById('locationStatus');
    if (!navigator.geolocation) {
        status.textContent = 'Location is not supported by this browser.';
        alert('Your browser does not support GPS location.');
        return;
    }

    status.textContent = 'Getting your current location...';
    navigator.geolocation.getCurrentPosition(
        function(position) {
            window.currentUserCoordinates = [
                position.coords.latitude,
                position.coords.longitude
            ];
            document.getElementById('start').value = 'My Current Location';
            status.textContent = 'Current location set as your route starting point.';
            updateUserCharacterMarker(
                window.currentUserCoordinates[0],
                window.currentUserCoordinates[1]
            );
            map.setView(window.currentUserCoordinates, 18);
            focusMapOnResult();
        },
        function(error) {
            status.textContent = 'Could not get location. Check browser permission and try again.';
            alert('Could not get your location. Allow location access and make sure the page is opened through HTTPS or localhost.');
        },
        { enableHighAccuracy: true, maximumAge: 5000, timeout: 15000 }
    );
}

function checkForOffRoute(latitude, longitude, accuracy) {
    if (!watchingLocation || !routeLine || rerouteInProgress) return;
    if (typeof accuracy === 'number' && accuracy > 40) return;

    const routePoints = routeLine.getLatLngs();
    if (!routePoints || !routePoints.length) return;

    // Compare GPS position with the nearest point along the displayed walking route.
    const metresPerDegree = 111320;
    let nearestMetres = Infinity;
    routePoints.forEach(function(point) {
        const meanLat = (latitude + point.lat) / 2;
        const dx = (point.lng - longitude) * metresPerDegree * Math.cos(meanLat * Math.PI / 180);
        const dy = (point.lat - latitude) * metresPerDegree;
        nearestMetres = Math.min(nearestMetres, Math.hypot(dx, dy));
    });

    if (nearestMetres > 60) {
        offRouteFixCount += 1;
    } else {
        offRouteFixCount = 0;
        return;
    }

    // Require several consistent GPS readings to avoid rerouting due to GPS drift.
    if (offRouteFixCount < 3 || Date.now() - lastRerouteAt < 20000) return;

    const destinationInput = document.getElementById('destination');
    if (!destinationInput || !destinationInput.value.trim()) return;

    rerouteInProgress = true;
    lastRerouteAt = Date.now();
    offRouteFixCount = 0;
    const status = document.getElementById('liveNavigationStatus');
    if (status) status.textContent = 'You appear to be off route. Finding a new walking route…';
    document.getElementById('currentInstruction').textContent = '↻ Recalculating your route from your current location…';
    document.getElementById('start').value = 'My current location';

    findRoute().then(function() {
        rerouteInProgress = false;
        if (watchingLocation) {
            const liveStatus = document.getElementById('liveNavigationStatus');
            if (liveStatus) liveStatus.textContent = 'New route ready. Live GPS tracking is continuing.';
            document.getElementById('locationStatus').textContent = 'Live tracking is on.';
        }
    }).catch(function() {
        rerouteInProgress = false;
        if (status) status.textContent = 'Could not recalculate route. Continue safely and try again.';
    });
}

function updateLiveRouteMetrics(latitude, longitude) {
    const panel = document.getElementById('liveRouteMetrics');
    if (!panel || !window.currentRouteDestination) return;
    const target = window.currentRouteDestination;
    const toRad = function(v) { return v * Math.PI / 180; };
    const R = 6371000;
    const dLat = toRad(target.lat - latitude);
    const dLon = toRad(target.lng - longitude);
    const a = Math.sin(dLat/2) * Math.sin(dLat/2) +
        Math.cos(toRad(latitude)) * Math.cos(toRad(target.lat)) *
        Math.sin(dLon/2) * Math.sin(dLon/2);
    const metres = 2 * R * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
    const kmText = metres >= 1000 ? (metres/1000).toFixed(2) + ' km' : Math.round(metres) + ' m';
    // Time is an approximate walking estimate, not a live traffic prediction.
    const minutes = Math.max(1, Math.ceil((metres / 1000) / 4.5 * 60));
    panel.innerHTML = '<div class="route-stat"><strong>' + kmText + '</strong><span>Distance to destination (straight-line)</span></div>' +
        '<div class="route-stat"><strong>' + minutes + ' min</strong><span>Approx. walking time</span></div>' +
        '<div class="route-stat"><strong>GPS active</strong><span>Navigation status</span></div>';
}

function startLiveNavigation() {
    const status = document.getElementById('liveNavigationStatus');
    if (!window.currentRouteSteps || !window.currentRouteSteps.length || !window.currentRouteDestination) {
        status.textContent = 'Find a route first, then start live navigation.';
        document.getElementById('currentInstruction').textContent = 'Choose a starting point and destination before starting live navigation.';
        return;
    }
    if (!navigator.geolocation) {
        status.textContent = 'GPS is not supported by this browser.';
        return;
    }
    if (watchingLocation) {
        navigator.geolocation.clearWatch(locationWatchId);
        watchingLocation = false;
        locationWatchId = null;
        turnAnnouncementsEnabled = false;
        navigationMovementOrigin = null;
        navigationMovementDetected = false;
        if ('speechSynthesis' in window) window.speechSynthesis.cancel();
        document.getElementById('liveNavigationButton').textContent = '▶️ Start Live Navigation';
        status.textContent = 'Live navigation stopped.';
        const metrics = document.getElementById('liveRouteMetrics');
        if (metrics) metrics.innerHTML = '<div class="route-stat"><strong>—</strong><span>Remaining distance</span></div><div class="route-stat"><strong>—</strong><span>Approx. time left</span></div><div class="route-stat"><strong>Stopped</strong><span>Navigation status</span></div>';
        document.getElementById('locationStatus').textContent = 'Live tracking stopped.';
        return;
    }
    // A tap is required to authorize GPS and speech on mobile browsers.
    // Voice guidance waits until GPS confirms that the user has actually moved.
    turnAnnouncementsEnabled = false;
    nextStepToAnnounce = 0;
    navigationMovementOrigin = null;
    navigationMovementDetected = false;
    document.getElementById('liveNavigationButton').textContent = '⏹ Stop Live Navigation';
    status.textContent = 'Requesting GPS permission…';
    document.getElementById('voiceStatus').textContent = 'Waiting for GPS to detect that you have started moving…';
    showMyLocation();
}

function showMyLocation() {
    const status = document.getElementById('locationStatus');

    if (!navigator.geolocation) {
        status.textContent = 'Location tracking is not supported.';
        return;
    }

    if (watchingLocation) {
        navigator.geolocation.clearWatch(locationWatchId);
        watchingLocation = false;
        locationWatchId = null;
        status.textContent = 'Live tracking stopped.';
        const liveButton = document.getElementById('liveNavigationButton');
        if (liveButton) liveButton.textContent = '▶️ Start Live Navigation';
        const liveStatus = document.getElementById('liveNavigationStatus');
        if (liveStatus) liveStatus.textContent = 'Live navigation is off.';
        return;
    }

    status.textContent = 'Starting live tracking...';
    watchingLocation = true;

    locationWatchId = navigator.geolocation.watchPosition(
        function(position) {
            const latitude = position.coords.latitude;
            const longitude = position.coords.longitude;
            window.currentUserCoordinates = [latitude, longitude];
            updateLiveRouteMetrics(latitude, longitude);

            if (watchingLocation && !navigationMovementDetected) {
                if (!navigationMovementOrigin) {
                    navigationMovementOrigin = { lat: latitude, lng: longitude };
                } else {
                    const movedMetres = getDistanceInMeters(
                        navigationMovementOrigin.lat,
                        navigationMovementOrigin.lng,
                        latitude,
                        longitude
                    );
                    if (movedMetres >= 5) {
                        navigationMovementDetected = true;
                        turnAnnouncementsEnabled = true;
                        nextStepToAnnounce = 0;
                        document.getElementById('voiceStatus').textContent =
                            '🔊 Movement detected. Voice navigation is now active.';
                        const startMessage = new SpeechSynthesisUtterance(
                            'You have started moving. Follow the route on the map. I will announce upcoming turns.'
                        );
                        startMessage.lang = 'en-GB';
                        startMessage.rate = 0.92;
                        window.speechSynthesis.cancel();
                        window.speechSynthesis.speak(startMessage);
                    }
                }
            }
            checkUpcomingTurn(latitude, longitude);
            checkForOffRoute(latitude, longitude, position.coords.accuracy);
            // Detect arrival near the selected destination (about 30 metres).
            if (window.currentRouteDestination && routeDestinationMarker) {
                const target = routeDestinationMarker.getLatLng();
                const earthRadius = 6371000;
                const toRadians = function(value) { return value * Math.PI / 180; };
                const dLat = toRadians(target.lat - latitude);
                const dLng = toRadians(target.lng - longitude);
                const a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
                    Math.cos(toRadians(latitude)) * Math.cos(toRadians(target.lat)) *
                    Math.sin(dLng / 2) * Math.sin(dLng / 2);
                const metresToDestination = 2 * earthRadius * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
                if (metresToDestination <= 30 && watchingLocation) {
                    navigator.geolocation.clearWatch(locationWatchId);
                    watchingLocation = false;
                    locationWatchId = null;
                    turnAnnouncementsEnabled = false;
                    if ('speechSynthesis' in window) {
                        window.speechSynthesis.cancel();
                        const arrivalSpeech = new SpeechSynthesisUtterance('You have arrived at your destination.');
                        window.speechSynthesis.speak(arrivalSpeech);
                    }
                    document.getElementById('liveNavigationButton').textContent = '▶️ Start Live Navigation';
                    document.getElementById('liveNavigationStatus').textContent = 'You have arrived at your destination!';
                    document.getElementById('currentInstruction').textContent = '🎉 You have arrived at your destination!';
                    document.getElementById('locationStatus').textContent = 'Destination reached. Live tracking stopped.';
                }
            }
            updateUserCharacterMarker(latitude, longitude);

            // Keep the moving character visible while live navigation is active.
            map.setView([latitude, longitude], Math.max(map.getZoom(), 18), { animate: true });
            focusMapOnResult();
            status.textContent = 'Live tracking is on. Click the button again to stop.';
            const liveStatus = document.getElementById('liveNavigationStatus');
            if (liveStatus && watchingLocation) liveStatus.textContent = 'GPS active — map is following your position.';
        },
        function(error) {
            status.textContent = 'Location unavailable. Check your browser permission and try again.';
            watchingLocation = false;
            locationWatchId = null;
        },
        {
            enableHighAccuracy: true,
            maximumAge: 2000,
            timeout: 10000
        }
    );
}

function playRouteReadySignal() {
    // A brief, non-intrusive beep signals that the route is ready.
    try {
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (!AudioContextClass) return;
        const context = new AudioContextClass();
        const oscillator = context.createOscillator();
        const gain = context.createGain();
        oscillator.type = 'sine';
        oscillator.frequency.value = 880;
        gain.gain.value = 0.06;
        oscillator.connect(gain);
        gain.connect(context.destination);
        oscillator.start();
        oscillator.stop(context.currentTime + 0.12);
        oscillator.onended = function() { context.close(); };
    } catch (error) {
        // Voice directions will still start if the browser blocks the beep.
    }
}

function speakDirections(autoStarted) {
    const steps = document.querySelectorAll('#stepsList li');
    const status = document.getElementById('voiceStatus');

    if (!('speechSynthesis' in window)) {
        status.textContent =
            'Sorry, your browser does not support voice navigation.';
        return;
    }

    if (steps.length === 0) {
        status.textContent =
            'Find a route first before reading directions.';
        return;
    }

    window.speechSynthesis.cancel();

    const instructions = [];

    steps.forEach(function(step, index) {
        // Read the text but skip the visual icon.
        const text = Array.from(step.childNodes)
            .filter(function(node) {
                return node.nodeType === Node.TEXT_NODE;
            })
            .map(function(node) {
                return node.textContent.trim();
            })
            .filter(Boolean)
            .join(' ');

        if (text) {
            instructions.push(
                'Step ' + (index + 1) + '. ' + text
            );
        }
    });

    const message = new SpeechSynthesisUtterance(
        (autoStarted ? 'Route found. Starting walking directions. ' : 'Your walking directions are as follows. ') +
        instructions.join('. ') +
        '. You have reached the end of the directions.'
    );

    message.lang = 'en-GB';
    message.rate = 0.9;

    message.onstart = function() {
        status.textContent = '🔊 Reading your walking directions...';
    };

    message.onend = function() {
        status.textContent = 'Finished reading directions.';
    };

    message.onerror = function() {
        status.textContent = 'Voice playback failed. Please try again.';
    };

    window.speechSynthesis.speak(message);
}

function stopSpeaking() {
    if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel();
    }

    document.getElementById('voiceStatus').textContent =
        'Voice playback stopped.';
}

let turnAnnouncementsEnabled = false;
let lastAnnouncedStep = -1;

function toggleTurnAnnouncements() {
    const status = document.getElementById('voiceStatus');

    if (!('speechSynthesis' in window)) {
        status.textContent = 'Voice announcements are not supported.';
        return;
    }

    turnAnnouncementsEnabled = !turnAnnouncementsEnabled;

    if (turnAnnouncementsEnabled) {
        lastAnnouncedStep = -1;
        status.textContent =
            'Turn announcements enabled. Find a route and allow location access.';
    } else {
        window.speechSynthesis.cancel();
        status.textContent = 'Turn announcements stopped.';
    }
}

function announceTurn(instruction) {
    if (!turnAnnouncementsEnabled || !instruction) return;

    window.speechSynthesis.cancel();

    const message = new SpeechSynthesisUtterance(
        'Upcoming direction: ' + instruction
    );

    message.lang = 'en-GB';
    message.rate = 0.9;

    window.speechSynthesis.speak(message);
}

function getDistanceInMeters(lat1, lon1, lat2, lon2) {
    const radians = function(degrees) {
        return degrees * Math.PI / 180;
    };

    const earthRadius = 6371000;

    const dLat = radians(lat2 - lat1);
    const dLon = radians(lon2 - lon1);

    const a =
        Math.sin(dLat / 2) ** 2 +
        Math.cos(radians(lat1)) *
        Math.cos(radians(lat2)) *
        Math.sin(dLon / 2) ** 2;

    return earthRadius * 2 *
        Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
}

let nextStepToAnnounce = 0;

function checkUpcomingTurn(latitude, longitude) {
    if (!turnAnnouncementsEnabled) return;

    const steps = window.currentRouteSteps;

    if (!steps || steps.length === 0) return;

    if (nextStepToAnnounce >= steps.length) return;

    const step = steps[nextStepToAnnounce];

    if (!step.maneuver || !step.maneuver.location) return;

    const turnLongitude = step.maneuver.location[0];
    const turnLatitude = step.maneuver.location[1];

    const distance = getDistanceInMeters(
        latitude,
        longitude,
        turnLatitude,
        turnLongitude
    );

    if (distance <= 30) {
        const instruction =
            step.maneuver.instruction ||
            step.maneuver.type.replace(/_/g, ' ') +
            (step.maneuver.modifier
                ? ' ' + step.maneuver.modifier.replace(/_/g, ' ')
                : '');

        announceTurn(instruction);
        nextStepToAnnounce++;
    }
}

function testTurnAnnouncement() {
    if (!('speechSynthesis' in window)) {
        document.getElementById('voiceStatus').textContent =
            'Voice is not supported by this browser.';
        return;
    }

    window.speechSynthesis.cancel();

    const message = new SpeechSynthesisUtterance(
        'This is a test of your Bowen Campus Navigator. ' +
        'In 30 metres, turn left. Your test is successful.'
    );

    message.lang = 'en-GB';
    message.rate = 0.9;

    document.getElementById('voiceStatus').textContent =
        'Testing voice announcements...';

    message.onend = function() {
        document.getElementById('voiceStatus').textContent =
            'Voice test completed successfully.';
    };

    window.speechSynthesis.speak(message);
}

let simulatedStepIndex = 0;

function simulateNextTurn() {
    const status = document.getElementById('voiceStatus');
    const steps = window.currentRouteSteps;

    if (!steps || steps.length === 0) {
        status.textContent = 'Find a route first, then start the simulation.';
        return;
    }

    if (simulatedStepIndex >= steps.length) {
        status.textContent = 'Simulation complete! You reached your destination.';
        simulatedStepIndex = 0;
        return;
    }

    const step = steps[simulatedStepIndex];
    const maneuver = step.maneuver || {};

    const instruction =
        maneuver.instruction ||
        (maneuver.type || 'continue').replace(/_/g, ' ') +
        (maneuver.modifier
            ? ' ' + maneuver.modifier.replace(/_/g, ' ')
            : '');

    status.textContent =
        'Simulation: step ' + (simulatedStepIndex + 1) +
        ' of ' + steps.length;
document.getElementById('currentInstruction').textContent =
    instruction;

const completed = simulatedStepIndex + 1;
const percentage = (completed / steps.length) * 100;

document.getElementById('routeProgress').style.width =
    percentage + '%';

document.getElementById('progressText').textContent =
    completed + ' of ' + steps.length + ' steps announced';

    const message = new SpeechSynthesisUtterance(instruction);
message.lang = 'en-GB';
window.speechSynthesis.cancel();
window.speechSynthesis.speak(message);
    simulatedStepIndex++;
}

function resetNavigation() {
    simulatedStepIndex = 0;
    nextStepToAnnounce = 0;
    lastAnnouncedStep = -1;

    if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel();
    }

    document.getElementById('currentInstruction').textContent =
        'Find a route to begin navigation.';

    document.getElementById('routeProgress').style.width = '0%';

    document.getElementById('progressText').textContent =
        '0 steps completed';

    document.getElementById('voiceStatus').textContent =
        'Navigation reset. Ready to start again.';
}


// Press Enter in any search/directions field to run the matching action.
document.getElementById('search').addEventListener('keydown', function(event) {
    if (event.key === 'Enter') {
        event.preventDefault();
        searchLocation();
    }
});

document.getElementById('start').addEventListener('keydown', function(event) {
    if (event.key === 'Enter') {
        event.preventDefault();
        const destination = document.getElementById('destination').value.trim();
        if (destination) {
            findRoute();
        } else {
            document.getElementById('destination').focus();
        }
    }
});

document.getElementById('destination').addEventListener('keydown', function(event) {
    if (event.key === 'Enter') {
        event.preventDefault();
        findRoute();
    }
});

</script>
</body>
</html>
