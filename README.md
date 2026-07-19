[index.html](https://github.com/user-attachments/files/30162738/index.html)
<!DOCTYPE html>
<html lang="ru" data-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Street Store by Шахов Макар — премиальный магазин уличной одежды. Эксклюзивные дропы, оригинальные кроссовки и лимитированные коллекции.">
    <meta name="author" content="Шахов Макар Денисович">
    <title>STREET STORE | by Шахов Макар</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
    
    <style>
        /* ============================== */
        /* === CORE VARIABLES === */
        /* ============================== */
        :root {
            --bg-primary: #FAFAFA;
            --bg-secondary: #FFFFFF;
            --bg-tertiary: #F3F4F6;
            --text-primary: #111827;
            --text-secondary: #6B7280;
            --text-muted: #9CA3AF;
            --accent: #EA580C;
            --accent-glow: rgba(234, 88, 12, 0.4);
            --accent-dark: #C2410C;
            --success: #059669;
            --danger: #DC2626;
            --border: #E5E7EB;
            --glass: rgba(255, 255, 255, 0.85);
            --glass-border: rgba(255, 255, 255, 0.3);
            --shadow-sm: 0 1px 3px rgba(0,0,0,0.06);
            --shadow-md: 0 4px 20px rgba(0,0,0,0.08);
            --shadow-lg: 0 10px 40px rgba(0,0,0,0.12);
            --shadow-glow: 0 0 30px var(--accent-glow);
            --font-main: 'Inter', sans-serif;
            --font-display: 'Space Grotesk', sans-serif;
            --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
            --radius: 12px;
        }

        [data-theme="dark"] {
            --bg-primary: #030712;
            --bg-secondary: #111827;
            --bg-tertiary: #1F2937;
            --text-primary: #F9FAFB;
            --text-secondary: #9CA3AF;
            --text-muted: #6B7280;
            --border: #374151;
            --glass: rgba(17, 24, 39, 0.85);
            --glass-border: rgba(255, 255, 255, 0.08);
        }

        * { box-sizing: border-box; margin: 0; padding: 0; outline: none; }
        
        html { scroll-behavior: smooth; }
        
        body {
            font-family: var(--font-main);
            background: var(--bg-primary);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
            cursor: none;
            transition: background 0.4s var(--ease-out), color 0.4s var(--ease-out);
        }

        a, button, input, select, textarea, [role="button"] { cursor: none; }
        img { max-width: 100%; display: block; user-select: none; -webkit-user-drag: none; }
        button { font-family: inherit; border: none; background: none; }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--bg-primary); }
        ::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 10px; }

        /* ============================== */
        /* === CURSOR SYSTEM === */
        /* ============================== */
        .cursor-dot, .cursor-ring {
            position: fixed; pointer-events: none; z-index: 99999;
            border-radius: 50%; transform: translate(-50%, -50%);
            mix-blend-mode: difference;
        }
        .cursor-dot { width: 8px; height: 8px; background: #fff; }
        .cursor-ring {
            width: 40px; height: 40px; border: 1.5px solid rgba(255,255,255,0.5);
            transition: width 0.3s, height 0.3s, background 0.3s, border-color 0.3s;
        }
        .cursor-ring.hover { width: 70px; height: 70px; background: rgba(234, 88, 12, 0.15); border-color: var(--accent); }
        .cursor-ring.click { transform: translate(-50%, -50%) scale(0.85); }
        
        @media (hover: none) { 
            body, a, button, input, select, textarea { cursor: auto !important; }
            .cursor-dot, .cursor-ring { display: none !important; }
        }

        /* ============================== */
        /* === SCROLL PROGRESS === */
        /* ============================== */
        .scroll-progress {
            position: fixed; top: 0; left: 0; height: 3px; width: 0%;
            background: linear-gradient(90deg, var(--accent), #F59E0B, var(--accent));
            background-size: 200% 100%; animation: gradientMove 3s linear infinite;
            z-index: 10000; transition: width 0.05s linear;
        }
        @keyframes gradientMove { 0% { background-position: 0% 50%; } 100% { background-position: 200% 50%; } }

        /* ============================== */
        /* === HEADER === */
        /* ============================== */
        header {
            position: sticky; top: 0; z-index: 1000;
            background: var(--glass); backdrop-filter: blur(20px) saturate(180%);
            -webkit-backdrop-filter: blur(20px) saturate(180%);
            border-bottom: 1px solid var(--border);
            padding: 0 2rem; height: 70px;
            display: flex; align-items: center; justify-content: space-between;
            transition: all 0.4s var(--ease-out);
        }
        header.scrolled { height: 60px; box-shadow: var(--shadow-md); }

        .logo {
            font-family: var(--font-display); font-size: 1.5rem; font-weight: 800;
            letter-spacing: -1px; text-transform: uppercase; color: var(--text-primary);
            text-decoration: none; display: flex; align-items: center; gap: 8px;
        }
        .logo span { color: var(--accent); }
        .logo-badge {
            font-size: 0.55rem; background: var(--accent); color: white;
            padding: 2px 6px; border-radius: 4px; font-weight: 700; letter-spacing: 0.5px;
            animation: pulse 2s ease-in-out infinite;
        }
        @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.6; } }

        nav { display: flex; gap: 2rem; align-items: center; }
        nav a {
            text-decoration: none; color: var(--text-secondary); font-weight: 500;
            font-size: 0.9rem; position: relative; transition: color 0.3s;
        }
        nav a::after {
            content: ''; position: absolute; bottom: -4px; left: 0; width: 0; height: 2px;
            background: var(--accent); transition: width 0.3s var(--ease-out);
        }
        nav a:hover { color: var(--text-primary); }
        nav a:hover::after { width: 100%; }

        .header-actions { display: flex; align-items: center; gap: 6px; }

        .icon-btn {
            width: 44px; height: 44px; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 1.2rem; color: var(--text-primary);
            transition: all 0.3s var(--ease-out); position: relative;
        }
        .icon-btn:hover { background: var(--bg-tertiary); color: var(--accent); transform: scale(1.05); }
        .icon-btn .badge {
            position: absolute; top: 6px; right: 6px; min-width: 18px; height: 18px;
            background: var(--accent); color: white; font-size: 0.65rem; font-weight: 700;
            border-radius: 10px; display: flex; align-items: center; justify-content: center;
            padding: 0 5px; border: 2px solid var(--bg-secondary);
            animation: badgePop 0.3s var(--ease-out);
        }
        .icon-btn .badge.hidden { display: none; }
        @keyframes badgePop { 0% { transform: scale(0); } 100% { transform: scale(1); } }

        /* Search */
        .search-wrapper { position: relative; }
        .search-input {
            width: 0; padding: 0; border: none; background: var(--bg-tertiary);
            border-radius: 25px; font-size: 0.9rem; color: var(--text-primary);
            transition: all 0.4s var(--ease-out); opacity: 0;
        }
        .search-wrapper.active .search-input { width: 260px; padding: 10px 20px 10px 44px; opacity: 1; }
        .search-wrapper .search-icon-abs {
            position: absolute; left: 14px; top: 50%; transform: translateY(-50%);
            color: var(--text-muted); pointer-events: none; opacity: 0; transition: opacity 0.3s;
        }
        .search-wrapper.active .search-icon-abs { opacity: 1; }
        
        .search-dropdown {
            position: absolute; top: calc(100% + 10px); right: 0; width: 380px;
            background: var(--bg-secondary); border: 1px solid var(--border);
            border-radius: var(--radius); box-shadow: var(--shadow-lg);
            max-height: 450px; overflow-y: auto; display: none; z-index: 200;
        }
        .search-wrapper.active .search-dropdown.has-results { display: block; animation: fadeDown 0.3s var(--ease-out); }
        @keyframes fadeDown { from { opacity: 0; transform: translateY(-10px); } to { opacity: 1; transform: translateY(0); } }

        .search-item {
            display: flex; gap: 12px; padding: 12px; border-bottom: 1px solid var(--border);
            transition: background 0.2s;
        }
        .search-item:last-child { border-bottom: none; }
        .search-item:hover { background: var(--bg-tertiary); }
        .search-item-img { width: 50px; height: 60px; border-radius: 8px; overflow: hidden; flex-shrink: 0; }
        .search-item-img img { width: 100%; height: 100%; object-fit: cover; }
        .search-item-info { flex: 1; min-width: 0; display: flex; flex-direction: column; justify-content: center; }
        .search-item-brand { font-size: 0.7rem; color: var(--text-muted); text-transform: uppercase; font-weight: 600; }
        .search-item-name { font-weight: 600; font-size: 0.85rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .search-item-price { font-weight: 700; color: var(--accent); font-size: 0.85rem; margin-top: 2px; }

        /* Mobile Menu */
        .burger { display: none; flex-direction: column; gap: 5px; width: 24px; background: none; border: none; }
        .burger span { width: 100%; height: 2px; background: var(--text-primary); border-radius: 2px; transition: all 0.3s var(--ease-out); }
        .burger.active span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
        .burger.active span:nth-child(2) { opacity: 0; }
        .burger.active span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

        .mobile-nav {
            position: fixed; inset: 0; background: var(--bg-secondary); z-index: 999;
            padding: 90px 2rem 2rem; transform: translateX(-100%);
            transition: transform 0.5s var(--ease-out); display: flex; flex-direction: column; gap: 0;
        }
        .mobile-nav.active { transform: translateX(0); }
        .mobile-nav a {
            display: block; padding: 1.2rem 0; font-size: 1.3rem; font-weight: 700;
            color: var(--text-primary); text-decoration: none; border-bottom: 1px solid var(--border);
        }

        /* ============================== */
        /* === MARQUEE === */
        /* ============================== */
        .marquee-bar {
            background: var(--text-primary); color: var(--bg-primary);
            padding: 8px 0; overflow: hidden; white-space: nowrap; font-size: 0.8rem; font-weight: 600; letter-spacing: 0.5px;
        }
        .marquee-track { display: inline-block; animation: marquee 35s linear infinite; padding-left: 100%; }
        .marquee-track span { margin: 0 3rem; }
        @keyframes marquee { to { transform: translateX(-100%); } }

        /* ============================== */
        /* === HERO SECTION === */
        /* ============================== */
        .hero {
            position: relative; min-height: 90vh; display: flex; align-items: center;
            overflow: hidden; padding: 0 2rem;
        }
        .hero-bg {
            position: absolute; inset: 0; z-index: 0;
            background: url('https://images.unsplash.com/photo-1523398002811-999ca8dec234?w=1920&q=80') center/cover no-repeat;
        }
        .hero-overlay {
            position: absolute; inset: 0; z-index: 1;
            background: linear-gradient(135deg, rgba(0,0,0,0.8) 0%, rgba(0,0,0,0.4) 50%, rgba(234,88,12,0.2) 100%);
        }
        .hero-particles {
            position: absolute; inset: 0; z-index: 2; overflow: hidden;
        }
        .particle {
            position: absolute; width: 4px; height: 4px; background: rgba(255,255,255,0.3);
            border-radius: 50%; animation: particleFloat linear infinite;
        }
        @keyframes particleFloat {
            0% { transform: translateY(100vh) scale(0); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(-10vh) scale(1); opacity: 0; }
        }

        .hero-content {
            position: relative; z-index: 3; max-width: 1400px; margin: 0 auto; width: 100%;
            display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: center;
        }
        .hero-text { color: white; }
        .hero-tag {
            display: inline-flex; align-items: center; gap: 8px;
            padding: 8px 16px; background: rgba(255,255,255,0.1); backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.2); border-radius: 30px;
            font-size: 0.8rem; font-weight: 600; margin-bottom: 1.5rem;
            animation: fadeInUp 0.8s var(--ease-out) both;
        }
        .hero-tag .dot { width: 8px; height: 8px; background: var(--accent); border-radius: 50%; animation: pulse 1.5s infinite; }
        
        .hero h1 {
            font-family: var(--font-display); font-size: clamp(2.5rem, 6vw, 5rem);
            font-weight: 800; line-height: 1.05; letter-spacing: -2px; margin-bottom: 1.5rem;
            animation: fadeInUp 0.8s var(--ease-out) 0.1s both;
        }
        .hero h1 .gradient {
            background: linear-gradient(135deg, var(--accent), #F59E0B);
            -webkit-background-clip: text; background-clip: text; -webkit-text-fill-color: transparent;
        }
        .hero p {
            font-size: 1.15rem; color: rgba(255,255,255,0.8); max-width: 500px;
            margin-bottom: 2.5rem; line-height: 1.7;
            animation: fadeInUp 0.8s var(--ease-out) 0.2s both;
        }
        .hero-btns {
            display: flex; gap: 1rem; flex-wrap: wrap;
            animation: fadeInUp 0.8s var(--ease-out) 0.3s both;
        }
        .btn {
            padding: 16px 32px; border-radius: 50px; font-weight: 700; font-size: 0.9rem;
            text-transform: uppercase; letter-spacing: 0.5px; transition: all 0.3s var(--ease-out);
            display: inline-flex; align-items: center; gap: 8px; text-decoration: none;
        }
        .btn-primary {
            background: var(--accent); color: white; box-shadow: 0 4px 20px var(--accent-glow);
        }
        .btn-primary:hover { background: var(--accent-dark); transform: translateY(-3px); box-shadow: 0 8px 30px var(--accent-glow); }
        .btn-outline {
            border: 2px solid rgba(255,255,255,0.3); color: white; backdrop-filter: blur(10px);
        }
        .btn-outline:hover { background: rgba(255,255,255,0.1); border-color: white; }

        .hero-stats {
            display: flex; gap: 3rem; margin-top: 3rem;
            animation: fadeInUp 0.8s var(--ease-out) 0.4s both;
        }
        .stat-val { font-family: var(--font-display); font-size: 2.2rem; font-weight: 800; color: white; }
        .stat-label { font-size: 0.8rem; color: rgba(255,255,255,0.6); text-transform: uppercase; letter-spacing: 1px; }

        .hero-visual {
            position: relative; display: flex; justify-content: center; align-items: center;
            animation: fadeInRight 1s var(--ease-out) 0.3s both;
        }
        .hero-card {
            position: relative; width: 380px; height: 480px; border-radius: 24px; overflow: hidden;
            box-shadow: 0 20px 60px rgba(0,0,0,0.4); transform: perspective(1000px) rotateY(-5deg) rotateX(2deg);
            transition: transform 0.5s var(--ease-out);
        }
        .hero-card:hover { transform: perspective(1000px) rotateY(0) rotateX(0); }
        .hero-card img { width: 100%; height: 100%; object-fit: cover; }
        .hero-card-overlay {
            position: absolute; bottom: 0; left: 0; right: 0; padding: 2rem;
            background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
            color: white;
        }
        .hero-float {
            position: absolute; background: var(--glass); backdrop-filter: blur(20px);
            border: 1px solid var(--glass-border); border-radius: 16px; padding: 14px 18px;
            display: flex; align-items: center; gap: 10px; box-shadow: var(--shadow-lg);
            animation: float 4s ease-in-out infinite; color: var(--text-primary);
        }
        .hero-float.f1 { top: 10%; right: -20px; animation-delay: 0s; }
        .hero-float.f2 { bottom: 20%; left: -30px; animation-delay: 2s; }
        .hero-float-icon { font-size: 1.5rem; }
        .hero-float-text { font-size: 0.8rem; font-weight: 700; }
        .hero-float-sub { font-size: 0.7rem; color: var(--text-secondary); }

        @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-15px); } }
        @keyframes fadeInUp { from { opacity: 0; transform: translateY(40px); } to { opacity: 1; transform: translateY(0); } }
        @keyframes fadeInRight { from { opacity: 0; transform: translateX(40px); } to { opacity: 1; transform: translateX(0); } }

        /* Timer */
        .timer-section {
            background: var(--bg-secondary); border-bottom: 1px solid var(--border);
            padding: 1.5rem 2rem; text-align: center;
        }
        .timer-inner { max-width: 800px; margin: 0 auto; }
        .timer-title { font-weight: 700; margin-bottom: 0.8rem; font-size: 1rem; display: flex; align-items: center; justify-content: center; gap: 8px; }
        .timer-grid { display: flex; justify-content: center; gap: 1rem; }
        .timer-unit {
            background: var(--bg-tertiary); border-radius: var(--radius); padding: 10px 16px;
            min-width: 70px; text-align: center;
        }
        .timer-num { font-family: var(--font-display); font-size: 1.8rem; font-weight: 800; color: var(--accent); line-height: 1; }
        .timer-label { font-size: 0.65rem; color: var(--text-muted); text-transform: uppercase; letter-spacing: 1px; margin-top: 4px; }

        /* ============================== */
        /* === FEATURES === */
        /* ============================== */
        .features { padding: 4rem 2rem; background: var(--bg-secondary); }
        .features-grid {
            max-width: 1400px; margin: 0 auto;
            display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1.5rem;
        }
        .feature-card {
            padding: 2rem; border-radius: var(--radius); border: 1px solid var(--border);
            transition: all 0.4s var(--ease-out); position: relative; overflow: hidden;
        }
        .feature-card::before {
            content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 3px;
            background: var(--accent); transform: scaleX(0); transform-origin: left;
            transition: transform 0.4s var(--ease-out);
        }
        .feature-card:hover { transform: translateY(-5px); box-shadow: var(--shadow-md); border-color: var(--accent); }
        .feature-card:hover::before { transform: scaleX(1); }
        .feature-icon { font-size: 2rem; margin-bottom: 1rem; }
        .feature-card h4 { font-size: 1rem; font-weight: 700; margin-bottom: 0.5rem; }
        .feature-card p { font-size: 0.85rem; color: var(--text-secondary); line-height: 1.5; }

        /* ============================== */
        /* === CATALOG === */
        /* ============================== */
        .catalog { max-width: 1400px; margin: 0 auto; padding: 4rem 2rem; }
        
        .section-head {
            display: flex; justify-content: space-between; align-items: flex-end;
            margin-bottom: 2rem; flex-wrap: wrap; gap: 1rem;
        }
        .section-title {
            font-family: var(--font-display); font-size: clamp(1.8rem, 3vw, 2.5rem);
            font-weight: 800; letter-spacing: -1px;
        }
        .section-subtitle { color: var(--text-secondary); margin-top: 0.3rem; }
        .products-count-badge {
            background: var(--accent); color: white; padding: 6px 14px;
            border-radius: 20px; font-size: 0.8rem; font-weight: 700;
        }

        /* Filters */
        .filters-panel {
            background: var(--bg-secondary); border: 1px solid var(--border);
            border-radius: var(--radius); padding: 1.5rem; margin-bottom: 2rem;
        }
        .filters-row { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem; }
        .cat-pills { display: flex; gap: 8px; flex-wrap: wrap; overflow-x: auto; padding-bottom: 4px; }
        .cat-pill {
            padding: 8px 20px; border: 2px solid var(--border); border-radius: 30px;
            font-weight: 600; font-size: 0.85rem; color: var(--text-secondary);
            white-space: nowrap; transition: all 0.3s var(--ease-out);
        }
        .cat-pill:hover { border-color: var(--accent); color: var(--accent); }
        .cat-pill.active { background: var(--text-primary); color: var(--bg-primary); border-color: var(--text-primary); }

        .filters-extra {
            display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 1rem; margin-top: 1rem; padding-top: 1rem; border-top: 1px solid var(--border);
        }
        .filter-label { font-size: 0.75rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; color: var(--text-muted); margin-bottom: 6px; display: block; }
        .filter-select {
            width: 100%; padding: 10px 12px; border: 1px solid var(--border);
            border-radius: 8px; background: var(--bg-primary); color: var(--text-primary);
            font-size: 0.85rem; transition: border-color 0.3s;
        }
        .filter-select:focus { border-color: var(--accent); }
        
        .price-slider { width: 100%; }
        .price-slider input[type="range"] {
            width: 100%; -webkit-appearance: none; height: 4px;
            background: var(--border); border-radius: 4px; outline: none;
        }
        .price-slider input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none; width: 20px; height: 20px;
            background: var(--accent); border-radius: 50%; border: 3px solid var(--bg-secondary);
            box-shadow: var(--shadow-sm); cursor: pointer;
        }
        .price-display { display: flex; justify-content: space-between; font-size: 0.8rem; color: var(--text-secondary); margin-top: 6px; font-weight: 600; }

        .size-tags { display: flex; flex-wrap: wrap; gap: 6px; }
        .size-tag {
            padding: 6px 12px; border: 1px solid var(--border); border-radius: 6px;
            font-size: 0.75rem; font-weight: 600; color: var(--text-secondary);
            transition: all 0.2s;
        }
        .size-tag.active { background: var(--text-primary); color: var(--bg-primary); border-color: var(--text-primary); }

        .clear-btn { color: var(--accent); font-size: 0.8rem; font-weight: 600; text-decoration: underline; background: none; border: none; align-self: flex-end; }

        /* Product Grid */
        .product-grid {
            display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 24px;
        }
        .product-grid.list-view { grid-template-columns: 1fr; }
        .product-grid.list-view .p-card { display: grid; grid-template-columns: 220px 1fr; }
        .product-grid.list-view .p-card-img { height: 240px; }

        .p-card {
            background: var(--bg-secondary); border-radius: var(--radius); overflow: hidden;
            border: 1px solid var(--border); position: relative;
            transition: all 0.4s var(--ease-out); opacity: 0; transform: translateY(30px);
        }
        .p-card.visible { opacity: 1; transform: translateY(0); }
        .p-card:hover { transform: translateY(-8px); box-shadow: var(--shadow-lg); border-color: var(--accent); }

        .p-card-img {
            position: relative; height: 340px; overflow: hidden; background: var(--bg-tertiary);
        }
        .p-card-img img {
            width: 100%; height: 100%; object-fit: cover;
            transition: transform 0.6s var(--ease-out);
        }
        .p-card:hover .p-card-img img { transform: scale(1.08); }

        .p-badges { position: absolute; top: 12px; left: 12px; display: flex; flex-direction: column; gap: 6px; z-index: 2; }
        .p-badge {
            padding: 4px 12px; border-radius: 20px; font-size: 0.65rem; font-weight: 700;
            text-transform: uppercase; color: white;
        }
        .p-badge.hit { background: var(--accent); }
        .p-badge.new { background: var(--success); }
        .p-badge.sale { background: var(--danger); }
        .p-badge.premium { background: linear-gradient(135deg, #B8860B, #DAA520); }

        .p-actions {
            position: absolute; top: 12px; right: 12px; display: flex; flex-direction: column; gap: 8px;
            opacity: 0; transform: translateX(10px); transition: all 0.3s var(--ease-out); z-index: 2;
        }
        .p-card:hover .p-actions { opacity: 1; transform: translateX(0); }
        .p-action-btn {
            width: 40px; height: 40px; background: var(--bg-secondary); border-radius: 50%;
            display: flex; align-items: center; justify-content: center; font-size: 1rem;
            box-shadow: var(--shadow-md); transition: all 0.2s; color: var(--text-primary);
        }
        .p-action-btn:hover { transform: scale(1.1); color: var(--accent); }
        .p-action-btn.active.wl { color: var(--danger); }
        .p-action-btn.active.cmp { color: #3B82F6; }

        .p-rating {
            position: absolute; bottom: 12px; left: 12px;
            background: var(--glass); backdrop-filter: blur(10px);
            padding: 5px 10px; border-radius: 8px; font-size: 0.75rem; font-weight: 700;
            display: flex; align-items: center; gap: 4px; z-index: 2;
        }
        .p-rating .star { color: #F59E0B; }

        .p-info { padding: 1.2rem; display: flex; flex-direction: column; gap: 6px; }
        .p-brand { font-size: 0.7rem; color: var(--text-muted); text-transform: uppercase; font-weight: 700; letter-spacing: 0.5px; }
        .p-name { font-size: 1rem; font-weight: 700; line-height: 1.3; }
        .p-meta { display: flex; gap: 12px; font-size: 0.7rem; color: var(--text-muted); }
        .p-footer { display: flex; justify-content: space-between; align-items: center; margin-top: auto; padding-top: 10px; }
        .p-price-old { font-size: 0.75rem; color: var(--text-muted); text-decoration: line-through; }
        .p-price { font-size: 1.2rem; font-weight: 800; }
        .p-price.sale { color: var(--danger); }
        .add-btn {
            padding: 10px 20px; background: var(--text-primary); color: var(--bg-primary);
            border-radius: 8px; font-weight: 700; font-size: 0.8rem;
            transition: all 0.3s var(--ease-out); display: flex; align-items: center; gap: 6px;
        }
        .add-btn:hover { background: var(--accent); color: white; }
        .add-btn.added { background: var(--success); color: white; }

        .no-results { grid-column: 1 / -1; text-align: center; padding: 5rem 2rem; }
        .no-results-icon { font-size: 4rem; margin-bottom: 1rem; opacity: 0.4; }

        /* Skeleton */
        .p-card.skel { pointer-events: none; }
        .p-card.skel * { visibility: hidden; }
        .p-card.skel::after {
            content: ''; position: absolute; inset: 0;
            background: linear-gradient(90deg, var(--bg-tertiary) 25%, var(--border) 50%, var(--bg-tertiary) 75%);
            background-size: 200% 100%; animation: skel 1.5s infinite; visibility: visible;
        }
        @keyframes skel { to { background-position: -200% 0; } }

        /* Fly animation */
        .fly-img {
            position: fixed; z-index: 99999; pointer-events: none;
            width: 80px; height: 80px; border-radius: 50%; object-fit: cover;
            box-shadow: var(--shadow-lg);
        }

        /* ============================== */
        /* === WHEEL OF FORTUNE === */
        /* ============================== */
        .wheel-section {
            background: linear-gradient(135deg, #111827, #1F2937);
            padding: 5rem 2rem; text-align: center; color: white; position: relative; overflow: hidden;
        }
        .wheel-section::before {
            content: ''; position: absolute; inset: 0;
            background: radial-gradient(circle at 50% 50%, rgba(234,88,12,0.2), transparent 70%);
        }
        .wheel-content { position: relative; z-index: 2; max-width: 600px; margin: 0 auto; }
        .wheel-title { font-family: var(--font-display); font-size: 2.5rem; font-weight: 800; margin-bottom: 0.5rem; }
        .wheel-subtitle { color: rgba(255,255,255,0.7); margin-bottom: 2rem; }
        
        .wheel-container { position: relative; width: 300px; height: 300px; margin: 0 auto 2rem; }
        .wheel {
            width: 100%; height: 100%; border-radius: 50%;
            background: conic-gradient(
                #EA580C 0deg 45deg, #F59E0B 45deg 90deg,
                #059669 90deg 135deg, #3B82F6 135deg 180deg,
                #8B5CF6 180deg 225deg, #EC4899 225deg 270deg,
                #EF4444 270deg 315deg, #6366F1 315deg 360deg
            );
            border: 6px solid white; box-shadow: 0 0 40px rgba(234,88,12,0.4);
            transition: transform 4s cubic-bezier(0.17, 0.67, 0.12, 0.99);
            position: relative;
        }
        .wheel::after {
            content: '🎁'; position: absolute; top: 50%; left: 50%;
            transform: translate(-50%, -50%); font-size: 3rem;
            background: white; width: 60px; height: 60px; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            box-shadow: var(--shadow-md);
        }
        .wheel-pointer {
            position: absolute; top: -15px; left: 50%; transform: translateX(-50%);
            width: 0; height: 0; border-left: 15px solid transparent;
            border-right: 15px solid transparent; border-top: 25px solid white;
            z-index: 3; filter: drop-shadow(0 2px 4px rgba(0,0,0,0.3));
        }
        .spin-btn {
            padding: 18px 40px; background: var(--accent); color: white;
            border: none; border-radius: 50px; font-size: 1.1rem; font-weight: 800;
            text-transform: uppercase; letter-spacing: 1px;
            box-shadow: 0 0 30px var(--accent-glow); transition: all 0.3s;
        }
        .spin-btn:hover { transform: scale(1.05); box-shadow: 0 0 50px var(--accent-glow); }
        .spin-btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }
        .wheel-result {
            margin-top: 1.5rem; font-size: 1.3rem; font-weight: 700;
            min-height: 2rem; opacity: 0; transition: opacity 0.5s;
        }
        .wheel-result.show { opacity: 1; }

        /* ============================== */
        /* === BRANDS === */
        /* ============================== */
        .brands { padding: 4rem 2rem; background: var(--bg-secondary); border-top: 1px solid var(--border); }
        .brands-title { text-align: center; font-family: var(--font-display); font-size: 1.8rem; font-weight: 800; margin-bottom: 2.5rem; }
        .brands-grid {
            max-width: 1200px; margin: 0 auto;
            display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 1.5rem;
        }
        .brand-item {
            padding: 1.5rem; text-align: center; font-family: var(--font-display);
            font-size: 1.3rem; font-weight: 800; color: var(--text-muted);
            text-transform: uppercase; letter-spacing: 1px; border-radius: var(--radius);
            border: 1px solid transparent; transition: all 0.3s var(--ease-out);
        }
        .brand-item:hover { color: var(--text-primary); border-color: var(--border); background: var(--bg-tertiary); transform: scale(1.05); }

        /* ============================== */
        /* === NEWSLETTER === */
        /* ============================== */
        .newsletter {
            padding: 5rem 2rem; text-align: center; position: relative; overflow: hidden;
            background: var(--bg-tertiary);
        }
        .newsletter-inner { max-width: 550px; margin: 0 auto; position: relative; z-index: 2; }
        .newsletter h2 { font-family: var(--font-display); font-size: 2rem; font-weight: 800; margin-bottom: 0.5rem; }
        .newsletter p { color: var(--text-secondary); margin-bottom: 2rem; }
        .nl-form { display: flex; gap: 8px; flex-wrap: wrap; }
        .nl-form input {
            flex: 1; min-width: 200px; padding: 14px 20px; border: 2px solid var(--border);
            border-radius: 50px; background: var(--bg-secondary); color: var(--text-primary);
            font-size: 0.95rem; transition: border-color 0.3s;
        }
        .nl-form input:focus { border-color: var(--accent); }
        .nl-form button {
            padding: 14px 30px; background: var(--accent); color: white;
            border: none; border-radius: 50px; font-weight: 700; font-size: 0.9rem;
            transition: all 0.3s;
        }
        .nl-form button:hover { background: var(--accent-dark); transform: translateY(-2px); }

        /* ============================== */
        /* === REVIEWS === */
        /* ============================== */
        .reviews { padding: 5rem 2rem; background: var(--bg-secondary); border-top: 1px solid var(--border); }
        .reviews-inner { max-width: 1000px; margin: 0 auto; }
        .reviews-tabs { display: flex; gap: 0; border-bottom: 2px solid var(--border); margin-bottom: 2rem; }
        .rev-tab {
            padding: 12px 24px; font-weight: 600; color: var(--text-secondary);
            position: relative; transition: color 0.3s;
        }
        .rev-tab.active { color: var(--accent); }
        .rev-tab.active::after {
            content: ''; position: absolute; bottom: -2px; left: 0; right: 0;
            height: 2px; background: var(--accent);
        }
        .rev-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 3rem; }
        @media (max-width: 900px) { .rev-grid { grid-template-columns: 1fr; } }
        
        .rev-form { background: var(--bg-tertiary); padding: 1.5rem; border-radius: var(--radius); margin-bottom: 2rem; border: 1px solid var(--border); }
        .fg { margin-bottom: 1rem; }
        .fg label { display: block; font-size: 0.8rem; font-weight: 700; margin-bottom: 6px; }
        .fg input, .fg select, .fg textarea {
            width: 100%; padding: 10px 14px; border: 1px solid var(--border);
            border-radius: 8px; background: var(--bg-secondary); color: var(--text-primary);
            font-size: 0.9rem; font-family: inherit; transition: border-color 0.3s;
        }
        .fg input:focus, .fg select:focus, .fg textarea:focus { border-color: var(--accent); }
        .fg textarea { resize: vertical; min-height: 80px; }
        
        .stars-input { display: flex; gap: 4px; flex-direction: row-reverse; justify-content: flex-end; }
        .stars-input input { display: none; }
        .stars-input label { font-size: 1.8rem; color: var(--border); transition: color 0.2s; line-height: 1; }
        .stars-input label:hover, .stars-input label:hover ~ label, .stars-input input:checked ~ label { color: #F59E0B; }

        .submit-btn {
            width: 100%; padding: 12px; background: var(--accent); color: white;
            border: none; border-radius: 8px; font-weight: 700; transition: all 0.3s;
        }
        .submit-btn:hover { background: var(--accent-dark); }

        .rev-controls { display: flex; gap: 10px; margin-bottom: 1.5rem; }
        .rev-controls select { padding: 8px 12px; border: 1px solid var(--border); border-radius: 8px; background: var(--bg-secondary); color: var(--text-primary); font-size: 0.85rem; }

        .rev-card {
            background: var(--bg-tertiary); padding: 1.2rem; border-radius: var(--radius);
            margin-bottom: 12px; border: 1px solid var(--border); transition: box-shadow 0.3s;
        }
        .rev-card:hover { box-shadow: var(--shadow-md); }
        .rev-head { display: flex; align-items: center; gap: 12px; margin-bottom: 10px; }
        .rev-avatar {
            width: 40px; height: 40px; border-radius: 50%; color: white;
            display: flex; align-items: center; justify-content: center;
            font-weight: 700; font-size: 1rem; flex-shrink: 0;
        }
        .rev-author { font-weight: 700; font-size: 0.9rem; }
        .rev-date { font-size: 0.7rem; color: var(--text-muted); }
        .rev-stars { color: #F59E0B; margin-bottom: 8px; letter-spacing: 2px; }
        .rev-tag {
            display: inline-block; background: var(--bg-secondary); border: 1px solid var(--border);
            padding: 3px 10px; border-radius: 6px; font-size: 0.7rem; color: var(--text-secondary);
            margin-bottom: 8px; font-weight: 600;
        }
        .rev-text { font-size: 0.9rem; line-height: 1.6; margin-bottom: 10px; }
        .rev-votes { display: flex; gap: 8px; padding-top: 10px; border-top: 1px solid var(--border); }
        .vote-btn {
            padding: 6px 14px; border: 1px solid var(--border); border-radius: 6px;
            font-size: 0.8rem; font-weight: 600; color: var(--text-secondary);
            display: flex; align-items: center; gap: 6px; transition: all 0.2s; background: var(--bg-secondary);
        }
        .vote-btn:hover { border-color: var(--accent); color: var(--accent); }
        .vote-btn.active.helpful { background: rgba(5,150,105,0.1); color: var(--success); border-color: var(--success); }
        .vote-btn.active.not-helpful { background: rgba(220,38,38,0.1); color: var(--danger); border-color: var(--danger); }

        .empty-state { text-align: center; padding: 3rem; color: var(--text-muted); }
        .empty-icon { font-size: 3rem; margin-bottom: 1rem; opacity: 0.4; }

        /* ============================== */
        /* === FOOTER === */
        /* ============================== */
        footer { background: var(--text-primary); color: var(--bg-primary); padding: 4rem 2rem 1.5rem; }
        .footer-grid {
            max-width: 1400px; margin: 0 auto;
            display: grid; grid-template-columns: 2fr 1fr 1fr 1.5fr; gap: 3rem; margin-bottom: 3rem;
        }
        .footer-logo { font-family: var(--font-display); font-size: 1.5rem; font-weight: 800; text-transform: uppercase; margin-bottom: 1rem; }
        .footer-logo span { color: var(--accent); }
        .footer-desc { color: rgba(255,255,255,0.6); font-size: 0.9rem; line-height: 1.6; margin-bottom: 1.5rem; }
        .footer-col h4 { font-size: 0.8rem; text-transform: uppercase; letter-spacing: 1.5px; margin-bottom: 1.2rem; color: rgba(255,255,255,0.4); }
        .footer-col a { display: block; color: rgba(255,255,255,0.7); text-decoration: none; font-size: 0.9rem; margin-bottom: 10px; transition: color 0.3s; }
        .footer-col a:hover { color: var(--accent); }
        
        .contact-card {
            background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1);
            border-radius: var(--radius); padding: 1.2rem; margin-bottom: 1rem;
        }
        .contact-name { font-weight: 700; font-size: 0.95rem; margin-bottom: 8px; color: white; }
        .contact-row { display: flex; align-items: center; gap: 8px; font-size: 0.85rem; color: rgba(255,255,255,0.7); margin-bottom: 6px; }
        .contact-row a { color: rgba(255,255,255,0.7); margin-bottom: 0; }
        .contact-row a:hover { color: var(--accent); }

        .socials { display: flex; gap: 10px; margin-top: 1rem; }
        .social-btn {
            width: 40px; height: 40px; background: rgba(255,255,255,0.1); border-radius: 50%;
            display: flex; align-items: center; justify-content: center; color: white;
            text-decoration: none; font-size: 1.1rem; transition: all 0.3s;
        }
        .social-btn:hover { background: var(--accent); transform: translateY(-3px); }

        .footer-bottom {
            max-width: 1400px; margin: 0 auto; padding-top: 1.5rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            display: flex; justify-content: space-between; align-items: center;
            font-size: 0.8rem; color: rgba(255,255,255,0.4); flex-wrap: wrap; gap: 1rem;
        }
        .payments { display: flex; gap: 8px; }
        .payments span { padding: 4px 10px; background: rgba(255,255,255,0.08); border-radius: 4px; font-size: 0.7rem; font-weight: 600; }

        /* ============================== */
        /* === MODALS === */
        /* ============================== */
        .modal-bg {
            position: fixed; inset: 0; background: rgba(0,0,0,0.6); backdrop-filter: blur(8px);
            z-index: 5000; display: none; align-items: center; justify-content: center; padding: 1rem;
        }
        .modal-bg.active { display: flex; }
        .modal-box {
            background: var(--bg-secondary); border-radius: 20px; max-width: 1000px; width: 100%;
            max-height: 90vh; overflow-y: auto; position: relative;
            animation: modalIn 0.4s var(--ease-out); border: 1px solid var(--border);
        }
        @keyframes modalIn { from { opacity: 0; transform: translateY(30px) scale(0.95); } to { opacity: 1; transform: translateY(0) scale(1); } }
        .modal-close {
            position: absolute; top: 16px; right: 16px; width: 40px; height: 40px;
            background: var(--bg-tertiary); border-radius: 50%; display: flex;
            align-items: center; justify-content: center; font-size: 1.3rem; z-index: 10;
            transition: all 0.3s; color: var(--text-primary);
        }
        .modal-close:hover { background: var(--danger); color: white; transform: rotate(90deg); }

        /* Product Modal */
        .pm-grid { display: grid; grid-template-columns: 1fr 1fr; }
        @media (max-width: 768px) { .pm-grid { grid-template-columns: 1fr; } }
        
        .pm-gallery { padding: 2rem; background: var(--bg-tertiary); position: relative; }
        .pm-main-img {
            width: 100%; height: 420px; border-radius: var(--radius); overflow: hidden;
            position: relative; cursor: crosshair;
        }
        .pm-main-img img {
            width: 100%; height: 100%; object-fit: cover;
            transition: transform 0.3s; transform-origin: center;
        }
        .pm-main-img:hover img { transform: scale(1.8); }
        .pm-thumbs { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-top: 12px; }
        .pm-thumb {
            height: 80px; border-radius: 8px; overflow: hidden; border: 2px solid transparent;
            transition: all 0.2s;
        }
        .pm-thumb.active { border-color: var(--accent); }
        .pm-thumb img { width: 100%; height: 100%; object-fit: cover; }

        .pm-details { padding: 2rem; display: flex; flex-direction: column; gap: 14px; }
        .pm-brand { font-size: 0.85rem; color: var(--text-muted); text-transform: uppercase; font-weight: 700; }
        .pm-name { font-family: var(--font-display); font-size: 1.8rem; font-weight: 800; line-height: 1.2; }
        .pm-meta { display: flex; gap: 16px; font-size: 0.8rem; color: var(--text-secondary); flex-wrap: wrap; }
        .pm-rating { display: flex; align-items: center; gap: 8px; font-size: 0.9rem; }
        .pm-rating .stars { color: #F59E0B; }
        .pm-price { font-size: 2rem; font-weight: 800; color: var(--accent); display: flex; align-items: baseline; gap: 12px; }
        .pm-price .old { font-size: 1.1rem; color: var(--text-muted); text-decoration: line-through; font-weight: 600; }
        
        .pm-installment {
            background: var(--bg-tertiary); padding: 10px 14px; border-radius: 8px;
            font-size: 0.85rem; font-weight: 600; color: var(--accent);
            display: flex; align-items: center; gap: 8px;
        }
        .pm-watching {
            background: rgba(234,88,12,0.1); color: var(--accent); padding: 8px 14px;
            border-radius: 8px; font-size: 0.8rem; font-weight: 700;
            display: inline-flex; align-items: center; gap: 8px; width: fit-content;
        }

        .pm-tabs { display: flex; border-bottom: 2px solid var(--border); margin: 4px 0; }
        .pm-tab {
            padding: 10px 20px; font-weight: 600; font-size: 0.85rem; color: var(--text-secondary);
            position: relative; transition: color 0.3s;
        }
        .pm-tab.active { color: var(--accent); }
        .pm-tab.active::after { content: ''; position: absolute; bottom: -2px; left: 0; right: 0; height: 2px; background: var(--accent); }
        .pm-tab-content { display: none; }
        .pm-tab-content.active { display: block; }
        .pm-desc { font-size: 0.9rem; line-height: 1.7; color: var(--text-secondary); }
        
        .specs-table { width: 100%; }
        .spec-row { display: flex; justify-content: space-between; padding: 8px 0; border-bottom: 1px solid var(--border); font-size: 0.85rem; }
        .spec-row:last-child { border-bottom: none; }
        .spec-label { color: var(--text-muted); }
        .spec-val { font-weight: 600; }

        .size-sel-label { font-weight: 700; font-size: 0.9rem; display: flex; justify-content: space-between; align-items: center; }
        .size-guide-link { color: var(--accent); font-size: 0.8rem; font-weight: 600; text-decoration: underline; background: none; border: none; }
        .size-opts { display: flex; gap: 8px; flex-wrap: wrap; }
        .size-opt {
            min-width: 50px; height: 44px; padding: 0 12px; border: 2px solid var(--border);
            border-radius: 8px; font-weight: 700; font-size: 0.85rem;
            display: flex; align-items: center; justify-content: center;
            transition: all 0.2s; color: var(--text-primary);
        }
        .size-opt:hover { border-color: var(--text-primary); }
        .size-opt.active { background: var(--text-primary); color: var(--bg-primary); border-color: var(--text-primary); }
        .size-opt.oos { opacity: 0.3; text-decoration: line-through; pointer-events: none; }

        .stock-status { font-size: 0.85rem; font-weight: 600; color: var(--success); display: flex; align-items: center; gap: 6px; }

        .pm-actions { display: flex; gap: 10px; }
        .pm-add-btn {
            flex: 1; padding: 16px; background: var(--accent); color: white;
            border-radius: var(--radius); font-weight: 800; font-size: 1rem;
            text-transform: uppercase; transition: all 0.3s;
        }
        .pm-add-btn:hover { background: var(--accent-dark); transform: translateY(-2px); box-shadow: var(--shadow-glow); }
        .pm-add-btn:disabled { background: var(--border); color: var(--text-muted); cursor: not-allowed; transform: none; box-shadow: none; }
        .pm-wl-btn {
            width: 52px; height: 52px; border: 1px solid var(--border); border-radius: var(--radius);
            font-size: 1.2rem; transition: all 0.3s; color: var(--text-primary); background: var(--bg-secondary);
        }
        .pm-wl-btn:hover { color: var(--danger); border-color: var(--danger); }
        .pm-wl-btn.active { color: var(--danger); background: rgba(220,38,38,0.1); border-color: var(--danger); }

        .pm-ar-btn {
            width: 100%; padding: 12px; border: 2px dashed var(--border); border-radius: var(--radius);
            font-weight: 600; font-size: 0.85rem; color: var(--text-secondary);
            display: flex; align-items: center; justify-content: center; gap: 8px;
            transition: all 0.3s;
        }
        .pm-ar-btn:hover { border-color: var(--accent); color: var(--accent); background: rgba(234,88,12,0.05); }

        .pm-related { border-top: 1px solid var(--border); padding-top: 20px; margin-top: 10px; }
        .pm-related-title { font-weight: 700; margin-bottom: 12px; }
        .pm-related-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
        @media (max-width: 768px) { .pm-related-grid { grid-template-columns: repeat(2, 1fr); } }
        .pm-rel-item {
            background: var(--bg-tertiary); border-radius: 8px; overflow: hidden;
            transition: all 0.3s;
        }
        .pm-rel-item:hover { transform: translateY(-3px); box-shadow: var(--shadow-md); }
        .pm-rel-img { height: 110px; }
        .pm-rel-img img { width: 100%; height: 100%; object-fit: cover; }
        .pm-rel-info { padding: 8px; }
        .pm-rel-name { font-size: 0.8rem; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .pm-rel-price { font-size: 0.85rem; font-weight: 700; color: var(--accent); margin-top: 2px; }

        /* Cart Drawer */
        .cart-overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.5); backdrop-filter: blur(4px);
            z-index: 6000; opacity: 0; visibility: hidden; transition: all 0.3s;
        }
        .cart-overlay.active { opacity: 1; visibility: visible; }
        .cart-drawer {
            position: fixed; top: 0; right: 0; width: 100%; max-width: 460px; height: 100%;
            background: var(--bg-secondary); z-index: 6001; transform: translateX(100%);
            transition: transform 0.4s var(--ease-out); display: flex; flex-direction: column;
            box-shadow: -10px 0 40px rgba(0,0,0,0.15);
        }
        .cart-drawer.active { transform: translateX(0); }
        .cart-head { padding: 1.5rem; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; }
        .cart-head h2 { font-size: 1.3rem; font-weight: 800; }
        .cart-body { flex: 1; overflow-y: auto; padding: 1rem 1.5rem; }
        .cart-empty { text-align: center; padding: 4rem 1rem; color: var(--text-muted); }
        .cart-empty-icon { font-size: 4rem; margin-bottom: 1rem; opacity: 0.3; }
        
        .cart-item { display: flex; gap: 12px; padding: 14px 0; border-bottom: 1px solid var(--border); }
        .ci-img { width: 80px; height: 100px; border-radius: 8px; overflow: hidden; flex-shrink: 0; background: var(--bg-tertiary); }
        .ci-img img { width: 100%; height: 100%; object-fit: cover; }
        .ci-info { flex: 1; display: flex; flex-direction: column; justify-content: space-between; }
        .ci-brand { font-size: 0.7rem; color: var(--text-muted); text-transform: uppercase; font-weight: 600; }
        .ci-name { font-weight: 700; font-size: 0.9rem; }
        .ci-size { font-size: 0.75rem; color: var(--text-secondary); }
        .ci-price { font-weight: 800; color: var(--accent); }
        .ci-controls { display: flex; align-items: center; gap: 10px; }
        .qty-btn {
            width: 30px; height: 30px; border: 1px solid var(--border); border-radius: 6px;
            display: flex; align-items: center; justify-content: center; font-weight: 700;
            transition: all 0.2s; color: var(--text-primary); background: var(--bg-secondary);
        }
        .qty-btn:hover { border-color: var(--text-primary); }
        .qty-val { font-weight: 700; min-width: 24px; text-align: center; font-size: 0.9rem; }
        .ci-remove { margin-left: auto; color: var(--text-muted); font-size: 0.8rem; transition: color 0.2s; background: none; border: none; }
        .ci-remove:hover { color: var(--danger); }

        .cart-foot { padding: 1.5rem; border-top: 1px solid var(--border); background: var(--bg-tertiary); }
        .promo-row { display: flex; gap: 8px; margin-bottom: 1rem; }
        .promo-row input {
            flex: 1; padding: 10px; border: 1px solid var(--border); border-radius: 8px;
            background: var(--bg-secondary); color: var(--text-primary); font-size: 0.85rem;
        }
        .promo-row button {
            padding: 10px 16px; background: var(--text-primary); color: var(--bg-primary);
            border-radius: 8px; font-weight: 700; font-size: 0.8rem; transition: opacity 0.3s;
        }
        .promo-row button:hover { opacity: 0.8; }
        .promo-applied {
            background: rgba(5,150,105,0.1); color: var(--success); padding: 8px 12px;
            border-radius: 8px; font-size: 0.8rem; font-weight: 700; margin-bottom: 1rem;
            display: flex; justify-content: space-between; align-items: center;
        }
        .promo-remove { background: none; border: none; color: var(--success); font-size: 1rem; }
        
        .cart-summary { margin-bottom: 1rem; }
        .cs-row { display: flex; justify-content: space-between; padding: 4px 0; font-size: 0.9rem; }
        .cs-row.total { font-size: 1.2rem; font-weight: 800; padding-top: 10px; margin-top: 8px; border-top: 2px solid var(--border); }
        .cs-row.discount { color: var(--success); }
        
        .checkout-btn {
            width: 100%; padding: 16px; background: var(--accent); color: white;
            border-radius: var(--radius); font-weight: 800; font-size: 1rem;
            text-transform: uppercase; transition: all 0.3s;
        }
        .checkout-btn:hover { background: var(--accent-dark); transform: translateY(-2px); }
        .checkout-btn:disabled { background: var(--border); color: var(--text-muted); cursor: not-allowed; transform: none; }

        /* Checkout Modal */
        .checkout-modal .modal-box { max-width: 700px; }
        .ck-content { padding: 2rem; }
        .ck-steps { display: flex; justify-content: space-between; margin-bottom: 2rem; position: relative; }
        .ck-steps::before { content: ''; position: absolute; top: 20px; left: 10%; right: 10%; height: 2px; background: var(--border); z-index: 0; }
        .ck-step { display: flex; flex-direction: column; align-items: center; gap: 8px; position: relative; z-index: 1; }
        .step-num {
            width: 40px; height: 40px; background: var(--bg-secondary); border: 2px solid var(--border);
            border-radius: 50%; display: flex; align-items: center; justify-content: center;
            font-weight: 700; color: var(--text-muted); transition: all 0.3s;
        }
        .ck-step.active .step-num { background: var(--accent); color: white; border-color: var(--accent); }
        .ck-step.done .step-num { background: var(--success); color: white; border-color: var(--success); }
        .step-lbl { font-size: 0.75rem; font-weight: 600; color: var(--text-muted); }
        .ck-step.active .step-lbl { color: var(--text-primary); }
        .ck-step-content { display: none; }
        .ck-step-content.active { display: block; }
        .ck-nav { display: flex; justify-content: space-between; gap: 1rem; margin-top: 2rem; }
        .ck-back, .ck-next { padding: 14px 28px; border-radius: var(--radius); font-weight: 700; font-size: 0.9rem; transition: all 0.3s; }
        .ck-back { background: var(--bg-tertiary); color: var(--text-primary); border: 1px solid var(--border); }
        .ck-next { background: var(--accent); color: white; flex: 1; max-width: 200px; }
        .ck-back:hover { background: var(--border); }
        .ck-next:hover { background: var(--accent-dark); }

        .del-opts, .pay-opts { display: flex; flex-direction: column; gap: 10px; margin-top: 1rem; }
        .del-opt, .pay-opt {
            padding: 16px; border: 2px solid var(--border); border-radius: var(--radius);
            display: flex; justify-content: space-between; align-items: center;
            transition: all 0.3s;
        }
        .del-opt:hover, .pay-opt:hover { border-color: var(--accent); }
        .del-opt.active, .pay-opt.active { border-color: var(--accent); background: rgba(234,88,12,0.05); }
        .del-opt h4, .pay-opt h4 { font-size: 0.9rem; font-weight: 700; }
        .del-opt p { font-size: 0.75rem; color: var(--text-secondary); }
        .del-price { font-weight: 700; color: var(--accent); }
        .pay-icon { font-size: 1.5rem; margin-right: 12px; }

        /* Compare Bar */
        .compare-bar {
            position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%) translateY(200px);
            background: var(--text-primary); color: var(--bg-primary); padding: 12px 24px;
            border-radius: 50px; box-shadow: var(--shadow-xl); z-index: 4000;
            display: flex; align-items: center; gap: 16px; transition: transform 0.4s var(--ease-out);
        }
        .compare-bar.visible { transform: translateX(-50%) translateY(0); }
        .compare-bar button {
            background: var(--accent); color: white; padding: 8px 20px;
            border-radius: 25px; font-weight: 700; font-size: 0.8rem;
        }
        .compare-bar .clear-cmp { background: transparent; color: rgba(255,255,255,0.6); padding: 8px; }

        /* WhatsApp Float */
        .wa-float {
            position: fixed; bottom: 30px; left: 30px; z-index: 4000;
            width: 60px; height: 60px; background: #25D366; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 2rem; color: white; text-decoration: none;
            box-shadow: 0 4px 20px rgba(37,211,102,0.4);
            transition: all 0.3s; animation: waPulse 2s infinite;
        }
        .wa-float:hover { transform: scale(1.1); }
        @keyframes waPulse { 0%, 100% { box-shadow: 0 4px 20px rgba(37,211,102,0.4); } 50% { box-shadow: 0 4px 30px rgba(37,211,102,0.6); } }

        /* Back to Top */
        .btt {
            position: fixed; bottom: 30px; right: 30px; width: 50px; height: 50px;
            background: var(--accent); color: white; border-radius: 50%;
            display: flex; align-items: center; justify-content: center; font-size: 1.2rem;
            box-shadow: var(--shadow-lg); opacity: 0; visibility: hidden;
            transition: all 0.3s; z-index: 4000;
        }
        .btt.visible { opacity: 1; visibility: visible; }
        .btt:hover { transform: translateY(-4px); background: var(--accent-dark); }

        /* Toast */
        .toast-wrap { position: fixed; bottom: 30px; right: 30px; z-index: 10000; display: flex; flex-direction: column; gap: 10px; pointer-events: none; }
        .toast {
            background: var(--bg-secondary); border: 1px solid var(--border); padding: 14px 20px;
            border-radius: var(--radius); box-shadow: var(--shadow-lg); display: flex; align-items: center; gap: 12px;
            min-width: 300px; max-width: 420px; transform: translateX(150%); transition: transform 0.4s var(--ease-out);
            border-left: 4px solid var(--accent); pointer-events: auto;
        }
        .toast.show { transform: translateX(0); }
        .toast.success { border-left-color: var(--success); }
        .toast.error { border-left-color: var(--danger); }
        .toast.warning { border-left-color: #F59E0B; }
        .toast-icon { font-size: 1.3rem; }
        .toast-title { font-weight: 700; font-size: 0.85rem; }
        .toast-msg { font-size: 0.75rem; color: var(--text-secondary); }

        /* Photo Modal */
        .photo-modal {
            position: fixed; inset: 0; background: rgba(0,0,0,0.95); z-index: 8000;
            display: none; align-items: center; justify-content: center; padding: 2rem;
        }
        .photo-modal.active { display: flex; }
        .photo-modal img { max-width: 100%; max-height: 90vh; object-fit: contain; border-radius: var(--radius); }
        .photo-modal-close { position: absolute; top: 20px; right: 30px; font-size: 2.5rem; color: white; background: none; border: none; }

        /* ============================== */
        /* === RESPONSIVE === */
        /* ============================== */
        @media (max-width: 968px) {
            nav { display: none; }
            .burger { display: flex; }
            .hero-content { grid-template-columns: 1fr; text-align: center; }
            .hero p { margin-left: auto; margin-right: auto; }
            .hero-btns { justify-content: center; }
            .hero-stats { justify-content: center; }
            .hero-visual { display: none; }
            .footer-grid { grid-template-columns: 1fr 1fr; }
        }
        @media (max-width: 768px) {
            header { padding: 0 1rem; }
            .hero { min-height: 70vh; padding: 0 1rem; }
            .catalog { padding: 3rem 1rem; }
            .product-grid { grid-template-columns: repeat(2, 1fr); gap: 12px; }
            .p-card-img { height: 220px; }
            .p-info { padding: 0.8rem; }
            .p-name { font-size: 0.85rem; }
            .p-price { font-size: 1rem; }
            .add-btn { padding: 8px 12px; font-size: 0.7rem; }
            .footer-grid { grid-template-columns: 1fr; gap: 2rem; }
            .footer-bottom { flex-direction: column; text-align: center; }
            .cart-drawer { max-width: 100%; }
            .toast-wrap { left: 10px; right: 10px; bottom: 10px; }
            .toast { min-width: auto; }
            .btt { right: 15px; bottom: 15px; width: 44px; height: 44px; }
            .wa-float { left: 15px; bottom: 15px; width: 50px; height: 50px; font-size: 1.5rem; }
            .compare-bar { left: 10px; right: 10px; transform: translateX(0) translateY(200px); border-radius: var(--radius); }
            .compare-bar.visible { transform: translateX(0) translateY(0); }
            .pm-main-img { height: 300px; }
            .timer-grid { gap: 0.5rem; }
            .timer-unit { min-width: 55px; padding: 8px 10px; }
            .timer-num { font-size: 1.3rem; }
        }
        @media (max-width: 480px) {
            .product-grid { grid-template-columns: 1fr; }
            .p-card-img { height: 300px; }
            .hero h1 { font-size: 2rem; }
            .search-wrapper.active .search-input { width: 180px; }
            .search-dropdown { width: 300px; }
        }
    </style>
</head>
<body>
    <!-- Scroll Progress -->
    <div class="scroll-progress" id="scrollProgress"></div>
    
    <!-- Cursor -->
    <div class="cursor-dot" id="cursorDot"></div>
    <div class="cursor-ring" id="cursorRing"></div>

    <!-- Header -->
    <header id="header">
        <a href="#" class="logo">STREET<span>STORE</span><span class="logo-badge">BY МАКАР</span></a>
        <nav>
            <a href="#catalog">Каталог</a>
            <a href="#wheel">Бонусы</a>
            <a href="#brands">Бренды</a>
            <a href="#reviews">Отзывы</a>
            <a href="#contacts">Контакты</a>
        </nav>
        <div class="header-actions">
            <div class="search-wrapper" id="searchWrapper">
                <span class="search-icon-abs">🔍</span>
                <input type="text" class="search-input" id="searchInput" placeholder="Найти товар...">
                <div class="search-dropdown" id="searchDropdown"></div>
            </div>
            <button class="icon-btn" id="searchToggle" aria-label="Поиск">🔍</button>
            <button class="icon-btn" id="themeBtn" aria-label="Тема"><span id="themeIcon">🌙</span></button>
            <button class="icon-btn" id="wlBtn" aria-label="Избранное">❤️<span class="badge hidden" id="wlCount">0</span></button>
            <button class="icon-btn" id="cmpBtn" aria-label="Сравнение">⚖️<span class="badge hidden" id="cmpCount">0</span></button>
            <button class="icon-btn" id="cartBtn" aria-label="Корзина">🛒<span class="badge hidden" id="cartCount">0</span></button>
            <button class="burger" id="burgerBtn" aria-label="Меню"><span></span><span></span><span></span></button>
        </div>
    </header>

    <!-- Mobile Nav -->
    <div class="mobile-nav" id="mobileNav">
        <a href="#catalog" onclick="closeMobile()">Каталог</a>
        <a href="#wheel" onclick="closeMobile()">Бонусы</a>
        <a href="#brands" onclick="closeMobile()">Бренды</a>
        <a href="#reviews" onclick="closeMobile()">Отзывы</a>
        <a href="#contacts" onclick="closeMobile()">Контакты</a>
    </div>

    <!-- Marquee -->
    <div class="marquee-bar">
        <div class="marquee-track">
            <span>🔥 НОВАЯ КОЛЛЕКЦИЯ 2026</span><span>🚚 БЕСПЛАТНАЯ ДОСТАВКА ОТ 5000₽</span><span>↩️ ВОЗВРАТ 14 ДНЕЙ</span><span>✅ 100% ОРИГИНАЛ</span><span>💳 РАССРОЧКА 0%</span><span>🎁 ПОДАРОК К ЗАКАЗУ</span><span>📞 ПОДДЕРЖКА 24/7</span>
        </div>
    </div>

    <!-- Hero -->
    <section class="hero">
        <div class="hero-bg" id="heroBg"></div>
        <div class="hero-overlay"></div>
        <div class="hero-particles" id="particles"></div>
        <div class="hero-content">
            <div class="hero-text">
                <div class="hero-tag"><span class="dot"></span> Новая коллекция 2026</div>
                <h1>Стиль, который<br><span class="gradient">говорит за тебя</span></h1>
                <p>Премиальный стритвир от топовых брендов. Эксклюзивные дропы, лимитированные коллекции и лучший сервис от Шахова Макара.</p>
                <div class="hero-btns">
                    <a href="#catalog" class="btn btn-primary">Каталог →</a>
                    <a href="#wheel" class="btn btn-outline">🎰 Крутить колесо</a>
                </div>
                <div class="hero-stats">
                    <div><div class="stat-val">15K+</div><div class="stat-label">Клиентов</div></div>
                    <div><div class="stat-val">500+</div><div class="stat-label">Товаров</div></div>
                    <div><div class="stat-val">4.9★</div><div class="stat-label">Рейтинг</div></div>
                </div>
            </div>
            <div class="hero-visual">
                <div class="hero-card">
                    <img src="https://images.unsplash.com/photo-1552374196-1ab2a1c593e8?w=600&h=800&fit=crop" alt="Streetwear">
                    <div class="hero-card-overlay">
                        <div style="font-weight:800; font-size:1.2rem;">Nike Tech Fleece</div>
                        <div style="opacity:0.7; font-size:0.9rem;">8 990 ₽</div>
                    </div>
                </div>
                <div class="hero-float f1">
                    <div class="hero-float-icon">⚡</div>
                    <div><div class="hero-float-text">Доставка 1 день</div><div class="hero-float-sub">По Москве</div></div>
                </div>
                <div class="hero-float f2">
                    <div class="hero-float-icon">🛡️</div>
                    <div><div class="hero-float-text">100% Оригинал</div><div class="hero-float-sub">Гарантия</div></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Timer -->
    <div class="timer-section">
        <div class="timer-inner">
            <div class="timer-title">🔥 До конца распродажи осталось:</div>
            <div class="timer-grid">
                <div class="timer-unit"><div class="timer-num" id="tDays">00</div><div class="timer-label">Дней</div></div>
                <div class="timer-unit"><div class="timer-num" id="tHours">00</div><div class="timer-label">Часов</div></div>
                <div class="timer-unit"><div class="timer-num" id="tMins">00</div><div class="timer-label">Минут</div></div>
                <div class="timer-unit"><div class="timer-num" id="tSecs">00</div><div class="timer-label">Секунд</div></div>
            </div>
        </div>
    </div>

    <!-- Features -->
    <section class="features">
        <div class="features-grid">
            <div class="feature-card"><div class="feature-icon">🚀</div><h4>Быстрая доставка</h4><p>Москва — 1 день, Россия — 2-5 дней. Бесплатно от 5000₽</p></div>
            <div class="feature-card"><div class="feature-icon">🔄</div><h4>Лёгкий возврат</h4><p>14 дней на возврат. Бесплатный обмен размера</p></div>
            <div class="feature-card"><div class="feature-icon">💳</div><h4>Рассрочка 0%</h4><p>До 12 месяцев без переплат через Тинькофф</p></div>
            <div class="feature-card"><div class="feature-icon">🏆</div><h4>Только оригинал</h4><p>Прямые поставки от брендов. Сертификаты подлинности</p></div>
        </div>
    </section>

    <!-- Catalog -->
    <main class="catalog" id="catalog">
        <div class="section-head">
            <div>
                <div class="section-title">Каталог товаров</div>
                <div class="section-subtitle">Лучший стритвир в одном месте</div>
            </div>
            <div class="products-count-badge" id="prodCount">15 товаров</div>
        </div>

        <div class="filters-panel">
            <div class="filters-row">
                <div class="cat-pills" id="catPills">
                    <button class="cat-pill active" data-cat="all">Все</button>
                    <button class="cat-pill" data-cat="tshirt">Футболки</button>
                    <button class="cat-pill" data-cat="hoodie">Худи</button>
                    <button class="cat-pill" data-cat="pants">Штаны</button>
                    <button class="cat-pill" data-cat="jeans">Джинсы</button>
                    <button class="cat-pill" data-cat="tracksuit">Костюмы</button>
                    <button class="cat-pill" data-cat="sneakers">Кроссовки</button>
                </div>
                <div style="display:flex; gap:8px; align-items:center;">
                    <select class="filter-select" id="sortSel" style="width:auto;">
                        <option value="popular">По популярности</option>
                        <option value="new">Новинки</option>
                        <option value="price-asc">Цена ↑</option>
                        <option value="price-desc">Цена ↓</option>
                        <option value="rating">По рейтингу</option>
                    </select>
                </div>
            </div>
            <div class="filters-extra">
                <div>
                    <label class="filter-label">Цена</label>
                    <div class="price-slider">
                        <input type="range" id="priceRange" min="0" max="20000" value="20000" step="100">
                        <div class="price-display"><span>0 ₽</span><span id="priceVal">20 000 ₽</span></div>
                    </div>
                </div>
                <div>
                    <label class="filter-label">Бренд</label>
                    <select class="filter-select" id="brandSel">
                        <option value="all">Все бренды</option>
                        <option value="Nike">Nike</option>
                        <option value="Adidas">Adidas</option>
                        <option value="Puma">Puma</option>
                        <option value="Stone Island">Stone Island</option>
                    </select>
                </div>
                <div>
                    <label class="filter-label">Размер</label>
                    <div class="size-tags" id="sizeTags">
                        <span class="size-tag" data-size="XS">XS</span>
                        <span class="size-tag" data-size="S">S</span>
                        <span class="size-tag" data-size="M">M</span>
                        <span class="size-tag" data-size="L">L</span>
                        <span class="size-tag" data-size="XL">XL</span>
                        <span class="size-tag" data-size="XXL">XXL</span>
                    </div>
                </div>
                <div style="display:flex; align-items:flex-end;">
                    <button class="clear-btn" onclick="clearFilters()">✕ Сбросить</button>
                </div>
            </div>
        </div>

        <div class="product-grid" id="prodGrid">
            <article class="p-card skel"></article><article class="p-card skel"></article>
            <article class="p-card skel"></article><article class="p-card skel"></article>
            <article class="p-card skel"></article><article class="p-card skel"></article>
        </div>
    </main>

    <!-- Wheel of Fortune -->
    <section class="wheel-section" id="wheel">
        <div class="wheel-content">
            <div class="wheel-title">🎰 Колесо Фортуны</div>
            <div class="wheel-subtitle">Испытай удачу и получи скидку до 30%!</div>
            <div class="wheel-container">
                <div class="wheel-pointer"></div>
                <div class="wheel" id="wheelDisc"></div>
            </div>
            <button class="spin-btn" id="spinBtn" onclick="spinWheel()">Крутить колесо!</button>
            <div class="wheel-result" id="wheelResult"></div>
        </div>
    </section>

    <!-- Brands -->
    <section class="brands" id="brands">
        <div class="brands-title">Наши бренды</div>
        <div class="brands-grid">
            <div class="brand-item">Nike</div>
            <div class="brand-item">Adidas</div>
            <div class="brand-item">Puma</div>
            <div class="brand-item">Stone Island</div>
            <div class="brand-item">New Balance</div>
            <div class="brand-item">Vans</div>
            <div class="brand-item">Reebok</div>
            <div class="brand-item">Converse</div>
        </div>
    </section>

    <!-- Newsletter -->
    <section class="newsletter">
        <div class="newsletter-inner">
            <h2>📧 Подпишись на дропы</h2>
            <p>Получай уведомления о новых поступлениях и эксклюзивных скидках первым</p>
            <form class="nl-form" onsubmit="subscribe(event)">
                <input type="email" placeholder="Твой email" required>
                <button type="submit">Подписаться</button>
            </form>
        </div>
    </section>

    <!-- Reviews -->
    <section class="reviews" id="reviews">
        <div class="reviews-inner">
            <div class="section-title" style="text-align:center; margin-bottom:2rem;">Отзывы покупателей 💬</div>
            <div class="reviews-tabs">
                <button class="rev-tab active" data-tab="site">О магазине</button>
                <button class="rev-tab" data-tab="product">О товарах</button>
            </div>
            <div class="rev-grid">
                <div id="siteRevBlock">
                    <h3 style="margin-bottom:0.5rem;">Общие отзывы</h3>
                    <p style="color:var(--text-secondary); font-size:0.85rem; margin-bottom:1.5rem;">Расскажите о качестве обслуживания</p>
                    <form class="rev-form" id="siteRevForm">
                        <div class="fg"><label>Имя *</label><input type="text" name="author" required placeholder="Ваше имя"></div>
                        <div class="fg"><label>Оценка *</label><div class="stars-input"><input type="radio" name="rating" value="5" id="sr5" required><label for="sr5">★</label><input type="radio" name="rating" value="4" id="sr4"><label for="sr4">★</label><input type="radio" name="rating" value="3" id="sr3"><label for="sr3">★</label><input type="radio" name="rating" value="2" id="sr2"><label for="sr2">★</label><input type="radio" name="rating" value="1" id="sr1"><label for="sr1">★</label></div></div>
                        <div class="fg"><label>Отзыв *</label><textarea name="text" required placeholder="Ваши впечатления..."></textarea></div>
                        <button type="submit" class="submit-btn">Отправить</button>
                    </form>
                    <div class="rev-controls"><select id="siteSort"><option value="new">Сначала новые</option><option value="high">Высокий рейтинг</option><option value="low">Низкий рейтинг</option></select></div>
                    <div id="siteRevList"></div>
                </div>
                <div id="prodRevBlock" style="display:none;">
                    <h3 style="margin-bottom:0.5rem;">Отзывы о товарах</h3>
                    <p style="color:var(--text-secondary); font-size:0.85rem; margin-bottom:1.5rem;">Поделитесь опытом использования</p>
                    <form class="rev-form" id="prodRevForm">
                        <div class="fg"><label>Имя *</label><input type="text" name="author" required placeholder="Ваше имя"></div>
                        <div class="fg"><label>Товар *</label><select name="productId" required id="prodSel"><option value="">Выберите...</option></select></div>
                        <div class="fg"><label>Оценка *</label><div class="stars-input"><input type="radio" name="rating" value="5" id="pr5" required><label for="pr5">★</label><input type="radio" name="rating" value="4" id="pr4"><label for="pr4">★</label><input type="radio" name="rating" value="3" id="pr3"><label for="pr3">★</label><input type="radio" name="rating" value="2" id="pr2"><label for="pr2">★</label><input type="radio" name="rating" value="1" id="pr1"><label for="pr1">★</label></div></div>
                        <div class="fg"><label>Отзыв *</label><textarea name="text" required placeholder="Размер, качество..."></textarea></div>
                        <button type="submit" class="submit-btn">Отправить</button>
                    </form>
                    <div class="rev-controls"><select id="prodFilter"><option value="all">Все товары</option></select><select id="prodSort"><option value="new">Сначала новые</option><option value="high">Высокий рейтинг</option></select></div>
                    <div id="prodRevList"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contacts">
        <div class="footer-grid">
            <div class="footer-col">
                <div class="footer-logo">STREET<span>STORE</span></div>
                <div class="footer-desc">Премиальный магазин уличной одежды и кроссовок. Основан Шаховым Макаром Денисовичем. Более 15 000 довольных клиентов по всей России.</div>
                <div class="socials">
                    <a href="#" class="social-btn" aria-label="Telegram">✈️</a>
                    <a href="#" class="social-btn" aria-label="VK">💬</a>
                    <a href="#" class="social-btn" aria-label="Instagram">📷</a>
                    <a href="#" class="social-btn" aria-label="YouTube">▶️</a>
                </div>
            </div>
            <div class="footer-col">
                <h4>Магазин</h4>
                <a href="#catalog">Каталог</a>
                <a href="#brands">Бренды</a>
                <a href="#">Новинки</a>
                <a href="#">Распродажа</a>
                <a href="#wheel">Бонусы</a>
            </div>
            <div class="footer-col">
                <h4>Помощь</h4>
                <a href="#">Доставка и оплата</a>
                <a href="#">Возврат и обмен</a>
                <a href="#">Размерная сетка</a>
                <a href="#">FAQ</a>
                <a href="#">Политика конфиденциальности</a>
            </div>
            <div class="footer-col">
                <h4>Контакты</h4>
                <div class="contact-card">
                    <div class="contact-name">👤 Шахов Макар Денисович</div>
                    <div class="contact-row">📞 <a href="tel:+79199373009">8 (919) 937-30-09</a></div>
                    <div class="contact-row">📧 <a href="mailto:sahovm053@gmail.com">sahovm053@gmail.com</a></div>
                    <div class="contact-row">📍 Москва, ул. Тверская, 1</div>
                    <div class="contact-row">🕐 Ежедневно 10:00 — 22:00</div>
                </div>
            </div>
        </div>
        <div class="footer-bottom">
            <p>© 2026 Street Store by Шахов М.Д. Все права защищены.</p>
            <div class="payments"><span>VISA</span><span>MC</span><span>МИР</span><span>SBP</span><span>T-Pay</span></div>
        </div>
    </footer>

    <!-- Compare Bar -->
    <div class="compare-bar" id="cmpBar">
        <span id="cmpBarText">Выбрано: 0</span>
        <button onclick="openCompare()">Сравнить</button>
        <button class="clear-cmp" onclick="clearCompare()">✕</button>
    </div>

    <!-- WhatsApp -->
    <a href="https://wa.me/79199373009" target="_blank" class="wa-float" aria-label="WhatsApp">💬</a>

    <!-- Back to Top -->
    <button class="btt" id="bttBtn" aria-label="Наверх">↑</button>

    <!-- Toasts -->
    <div class="toast-wrap" id="toastWrap"></div>

    <!-- Photo Modal -->
    <div class="photo-modal" id="photoModal">
        <button class="photo-modal-close" onclick="closePhotoModal()">×</button>
        <img src="" alt="" id="photoModalImg">
    </div>

    <!-- Product Modal -->
    <div class="modal-bg" id="prodModal">
        <div class="modal-box" id="prodModalContent"></div>
    </div>

    <!-- Wishlist Modal -->
    <div class="modal-bg" id="wlModal">
        <div class="modal-box" style="max-width:700px;">
            <button class="modal-close" onclick="closeModal('wlModal')">×</button>
            <div style="padding:2rem;"><h2 style="margin-bottom:1.5rem;">Избранное ❤️</h2><div id="wlContent"></div></div>
        </div>
    </div>

    <!-- Compare Modal -->
    <div class="modal-bg" id="cmpModal">
        <div class="modal-box" style="max-width:1100px;">
            <button class="modal-close" onclick="closeModal('cmpModal')">×</button>
            <div style="padding:2rem;"><h2 style="margin-bottom:1.5rem;">Сравнение ⚖️</h2><div id="cmpContent"></div></div>
        </div>
    </div>

    <!-- Recently Viewed Modal -->
    <div class="modal-bg" id="rvModal">
        <div class="modal-box" style="max-width:800px;">
            <button class="modal-close" onclick="closeModal('rvModal')">×</button>
            <div style="padding:2rem;"><h2 style="margin-bottom:1.5rem;">Недавно просмотренные 👀</h2><div id="rvContent"></div></div>
        </div>
    </div>

    <!-- Checkout Modal -->
    <div class="modal-bg checkout-modal" id="ckModal">
        <div class="modal-box">
            <button class="modal-close" onclick="closeModal('ckModal')">×</button>
            <div class="ck-content">
                <h2 style="margin-bottom:1.5rem;">Оформление заказа</h2>
                <div class="ck-steps">
                    <div class="ck-step active" data-step="1"><div class="step-num">1</div><div class="step-lbl">Контакты</div></div>
                    <div class="ck-step" data-step="2"><div class="step-num">2</div><div class="step-lbl">Доставка</div></div>
                    <div class="ck-step" data-step="3"><div class="step-num">3</div><div class="step-lbl">Оплата</div></div>
                </div>
                <div class="ck-step-content active" data-step="1">
                    <div class="fg"><label>ФИО *</label><input type="text" id="ckName" placeholder="Иванов Иван Иванович"></div>
                    <div class="fg"><label>Телефон *</label><input type="tel" id="ckPhone" placeholder="+7 (999) 123-45-67"></div>
                    <div class="fg"><label>Email *</label><input type="email" id="ckEmail" placeholder="ivan@mail.ru"></div>
                </div>
                <div class="ck-step-content" data-step="2">
                    <h3 style="margin-bottom:0.5rem;">Способ доставки</h3>
                    <div class="del-opts">
                        <div class="del-opt active" data-del="courier" data-price="500"><div><h4>🚚 Курьер по Москве</h4><p>1-2 дня</p></div><div class="del-price">500 ₽</div></div>
                        <div class="del-opt" data-del="pickup" data-price="0"><div><h4>📦 Самовывоз</h4><p>Москва, ул. Тверская, 1</p></div><div class="del-price">Бесплатно</div></div>
                        <div class="del-opt" data-del="russia" data-price="800"><div><h4>📮 Почта России</h4><p>5-10 дней</p></div><div class="del-price">800 ₽</div></div>
                    </div>
                    <div class="fg" style="margin-top:1rem;"><label>Адрес</label><input type="text" id="ckAddr" placeholder="Город, улица, дом, квартира"></div>
                </div>
                <div class="ck-step-content" data-step="3">
                    <h3 style="margin-bottom:0.5rem;">Способ оплаты</h3>
                    <div class="pay-opts">
                        <div class="pay-opt active" data-pay="card"><span class="pay-icon">💳</span><div><h4>Банковская карта</h4><p style="font-size:0.75rem; color:var(--text-secondary);">Visa, MC, МИР</p></div></div>
                        <div class="pay-opt" data-pay="sbp"><span class="pay-icon">📱</span><div><h4>СБП</h4><p style="font-size:0.75rem; color:var(--text-secondary);">QR-код</p></div></div>
                        <div class="pay-opt" data-pay="cash"><span class="pay-icon">💵</span><div><h4>Наличные</h4><p style="font-size:0.75rem; color:var(--text-secondary);">При получении</p></div></div>
                    </div>
                    <div style="margin-top:1.5rem; padding:1rem; background:var(--bg-tertiary); border-radius:var(--radius);">
                        <div style="display:flex; justify-content:space-between; margin-bottom:6px;"><span>Товары:</span><span id="ckSub"></span></div>
                        <div style="display:flex; justify-content:space-between; margin-bottom:6px;"><span>Доставка:</span><span id="ckDel">500 ₽</span></div>
                        <div id="ckDiscRow" style="display:none; color:var(--success); display:flex; justify-content:space-between; margin-bottom:6px;"><span>Скидка:</span><span id="ckDisc"></span></div>
                        <div style="display:flex; justify-content:space-between; font-weight:800; font-size:1.2rem; padding-top:10px; border-top:2px solid var(--border); margin-top:8px;"><span>Итого:</span><span id="ckTotal"></span></div>
                    </div>
                </div>
                <div class="ck-nav">
                    <button class="ck-back" id="ckBack" onclick="ckPrev()">← Назад</button>
                    <button class="ck-next" id="ckNext" onclick="ckNext()">Далее →</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Cart Drawer -->
    <div class="cart-overlay" id="cartOverlay"></div>
    <aside class="cart-drawer" id="cartDrawer">
        <div class="cart-head"><h2>Корзина 🛒</h2><button class="modal-close" id="cartClose" style="position:static; width:36px; height:36px;">×</button></div>
        <div class="cart-body" id="cartBody">
            <div class="cart-empty" id="cartEmpty"><div class="cart-empty-icon">🛍️</div><p>Корзина пуста</p><p style="font-size:0.8rem; margin-top:8px; color:var(--text-muted);">Добавьте товары из каталога</p></div>
        </div>
        <div class="cart-foot">
            <div class="promo-row"><input type="text" id="promoIn" placeholder="Промокод"><button onclick="applyPromo()">OK</button></div>
            <div id="promoApplied" style="display:none;" class="promo-applied"><span id="promoText"></span><button class="promo-remove" onclick="removePromo()">✕</button></div>
            <div class="cart-summary">
                <div class="cs-row"><span>Товары (<span id="ciCount">0</span>)</span><span id="ciSub">0 ₽</span></div>
                <div class="cs-row discount" id="discRow" style="display:none;"><span>Скидка</span><span id="discAmt">0 ₽</span></div>
                <div class="cs-row total"><span>Итого:</span><span id="ciTotal">0 ₽</span></div>
            </div>
            <button class="checkout-btn" id="ckBtn" disabled onclick="openCheckout()">Оформить заказ</button>
        </div>
    </aside>

<script>
/* ======================================== */
/* === DATA === */
/* ======================================== */
const products = [
    { id:'1', name:'Essential Tee White', brand:'Nike', price:3490, oldPrice:4490, cat:'tshirt', imgs:['https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1583743814966-8936f5b7be1a?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1618354691373-d851c5c3a990?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1576566588028-4147f3842f27?w=600&h=700&fit=crop'], desc:'Классическая белая футболка из 100% хлопка премиум качества. Идеальная посадка, мягкая ткань.', specs:{'Материал':'100% хлопок','Сезон':'Весна/Лето','Страна':'Вьетнам','Уход':'30°C'}, sizes:['XS','S','M','L','XL','XXL'], oos:['XS'], rating:4.5, reviews:24, badge:'Хит', views:1240 },
    { id:'2', name:'Originals Trefoil', brand:'Adidas', price:2990, cat:'tshirt', imgs:['https://images.unsplash.com/photo-1583743814966-8936f5b7be1a?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1576566588028-4147f3842f27?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1618354691373-d851c5c3a990?w=600&h=700&fit=crop'], desc:'Легендарная футболка Adidas Originals с культовым логотипом Trefoil.', specs:{'Материал':'Хлопок 95%, Эластан 5%','Сезон':'Все сезоны','Страна':'Камбоджа','Уход':'40°C'}, sizes:['S','M','L','XL'], oos:[], rating:4.8, reviews:18, badge:'Новинка', isNew:true, views:890 },
    { id:'3', name:'Basic Cotton Black', brand:'Puma', price:2490, cat:'tshirt', imgs:['https://images.unsplash.com/photo-1576566588028-4147f3842f27?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1618354691373-d851c5c3a990?w=600&h=700&fit=crop'], desc:'Базовая чёрная футболка Puma из органического хлопка.', specs:{'Материал':'100% органический хлопок','Сезон':'Весна/Лето','Страна':'Бангладеш','Уход':'30°C'}, sizes:['S','M','L','XL','XXL'], oos:['XXL'], rating:4.2, reviews:12, views:650 },
    { id:'4', name:'Tech Fleece Hoodie', brand:'Nike', price:8990, oldPrice:10990, cat:'hoodie', imgs:['https://images.unsplash.com/photo-1556821840-3a63f95609a7?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1578768079052-aa75e6e171f5?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1614975058789-41316d0e2e9e?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1620799140408-edc6dcb6d633?w=600&h=700&fit=crop'], desc:'Революционное худи Nike Tech Fleece с инновационной технологией утепления.', specs:{'Материал':'Полиэстер 66%, Хлопок 34%','Сезон':'Осень/Зима','Страна':'Китай','Уход':'30°C'}, sizes:['S','M','L','XL','XXL'], oos:[], rating:4.9, reviews:45, badge:'Хит', views:2100 },
    { id:'5', name:'Trefoil Hoodie Grey', brand:'Adidas', price:7490, cat:'hoodie', imgs:['https://images.unsplash.com/photo-1578768079052-aa75e6e171f5?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1556821840-3a63f95609a7?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1614975058789-41316d0e2e9e?w=600&h=700&fit=crop'], desc:'Классическое серое худи Adidas с вышитым логотипом.', specs:{'Материал':'Хлопок 70%, Полиэстер 30%','Сезон':'Осень/Зима','Страна':'Вьетнам','Уход':'40°C'}, sizes:['S','M','L','XL'], oos:['S'], rating:4.6, reviews:32, views:1430 },
    { id:'6', name:'Essential Hoodie', brand:'Puma', price:5990, cat:'hoodie', imgs:['https://images.unsplash.com/photo-1614975058789-41316d0e2e9e?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1556821840-3a63f95609a7?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1620799140408-edc6dcb6d633?w=600&h=700&fit=crop'], desc:'Базовое худи Puma Essential из мягкого хлопка.', specs:{'Материал':'Хлопок 80%, Полиэстер 20%','Сезон':'Демисезон','Страна':'Камбоджа','Уход':'30°C'}, sizes:['S','M','L','XL','XXL'], oos:[], rating:4.3, reviews:21, views:980 },
    { id:'7', name:'Slim Fit Jeans', brand:'Stone Island', price:12900, cat:'jeans', imgs:['https://images.unsplash.com/photo-1542272604-787c3835535d?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1582142839970-2b9e04b60f65?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1604176354204-9268737828e4?w=600&h=700&fit=crop'], desc:'Премиальные джинсы Stone Island Slim Fit из итальянского денима.', specs:{'Материал':'Хлопок 98%, Эластан 2%','Сезон':'Все сезоны','Страна':'Италия','Уход':'30°C'}, sizes:['28','30','32','34','36'], oos:['28'], rating:4.7, reviews:28, badge:'Премиум', views:1650 },
    { id:'8', name:'Relaxed Jeans Blue', brand:'Nike', price:6990, cat:'jeans', imgs:['https://images.unsplash.com/photo-1582142839970-2b9e04b60f65?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1542272604-787c3835535d?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1604176354204-9268737828e4?w=600&h=700&fit=crop'], desc:'Свободные джинсы Nike Relaxed Fit из плотного денима.', specs:{'Материал':'100% хлопок','Сезон':'Все сезоны','Страна':'Бангладеш','Уход':'40°C'}, sizes:['30','32','34','36','38'], oos:[], rating:4.4, reviews:19, views:820 },
    { id:'9', name:'Cargo Pants Black', brand:'Stone Island', price:14500, cat:'pants', imgs:['https://images.unsplash.com/photo-1624378439575-d87057c8bb04?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1552902878-194a356a3f0c?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1473966968600-fa801b869a1a?w=600&h=700&fit=crop'], desc:'Технологичные карго-штаны Stone Island из прочной ткани рипстоп.', specs:{'Материал':'Хлопок 65%, Полиэстер 35%','Сезон':'Весна/Осень','Страна':'Италия','Уход':'30°C'}, sizes:['S','M','L','XL'], oos:[], rating:4.8, reviews:36, badge:'Хит', views:1890 },
    { id:'10', name:'Track Pants', brand:'Adidas', price:5490, cat:'pants', imgs:['https://images.unsplash.com/photo-1552902878-194a356a3f0c?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1624378439575-d87057c8bb04?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1473966968600-fa801b869a1a?w=600&h=700&fit=crop'], desc:'Классические спортивные штаны Adidas с тремя полосками.', specs:{'Материал':'Полиэстер 100%','Сезон':'Все сезоны','Страна':'Вьетнам','Уход':'40°C'}, sizes:['S','M','L','XL','XXL'], oos:['XXL'], rating:4.5, reviews:27, views:1120 },
    { id:'11', name:'Sport Suit Grey', brand:'Nike', price:11900, oldPrice:14900, cat:'tracksuit', imgs:['https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1518458028785-8fbcd101ebb9?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1571945153237-4929e783af4a?w=600&h=700&fit=crop'], desc:'Спортивный костюм Nike Tech Fleece. Технологичная ткань.', specs:{'Материал':'Полиэстер 66%, Хлопок 34%','Сезон':'Осень/Зима','Страна':'Китай','Уход':'30°C'}, sizes:['S','M','L','XL'], oos:[], rating:4.6, reviews:22, badge:'Новинка', isNew:true, views:1340 },
    { id:'12', name:'Jogger Set Black', brand:'Puma', price:8990, cat:'tracksuit', imgs:['https://images.unsplash.com/photo-1518458028785-8fbcd101ebb9?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1571945153237-4929e783af4a?w=600&h=700&fit=crop'], desc:'Чёрный костюм Puma из мягкого флиса.', specs:{'Материал':'Хлопок 80%, Полиэстер 20%','Сезон':'Демисезон','Страна':'Камбоджа','Уход':'30°C'}, sizes:['S','M','L','XL','XXL'], oos:['S'], rating:4.4, reviews:15, views:760 },
    { id:'13', name:'Air Force 1 White', brand:'Nike', price:10990, cat:'sneakers', imgs:['https://images.unsplash.com/photo-1549298916-b41d501d3772?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1587563871167-1ee9c731aefb?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1608231387042-66d1773070a5?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1595950653106-6c9ebd614d3a?w=600&h=700&fit=crop'], desc:'Легендарные Nike Air Force 1 в белом цвете. Натуральная кожа.', specs:{'Материал':'Натуральная кожа','Подошва':'Резина','Страна':'Вьетнам','Уход':'Средства для кожи'}, sizes:['40','41','42','43','44','45'], oos:[], rating:4.9, reviews:67, badge:'Легенда', views:3200 },
    { id:'14', name:'Ultraboost 22', brand:'Adidas', price:13990, cat:'sneakers', imgs:['https://images.unsplash.com/photo-1587563871167-1ee9c731aefb?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1549298916-b41d501d3772?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1608231387042-66d1773070a5?w=600&h=700&fit=crop'], desc:'Революционные Adidas Ultraboost 22 с технологией Boost.', specs:{'Материал':'Primeknit','Подошва':'Boost + Резина','Страна':'Китай','Уход':'Ручная стирка'}, sizes:['40','41','42','43','44'], oos:['40'], rating:4.7, reviews:52, badge:'Топ', views:2450 },
    { id:'15', name:'RS-X Sneakers', brand:'Puma', price:8990, oldPrice:10990, cat:'sneakers', imgs:['https://images.unsplash.com/photo-1608231387042-66d1773070a5?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1549298916-b41d501d3772?w=600&h=700&fit=crop','https://images.unsplash.com/photo-1595950653106-6c9ebd614d3a?w=600&h=700&fit=crop'], desc:'Массивные Puma RS-X в ретро-стиле 80-х.', specs:{'Материал':'Кожа + Текстиль','Подошва':'RS System','Страна':'Вьетнам','Уход':'Сухая чистка'}, sizes:['40','41','42','43','44','45'], oos:[], rating:4.5, reviews:38, views:1580 }
];

const catNames = { tshirt:'Футболка', hoodie:'Худи', jeans:'Джинсы', pants:'Штаны', tracksuit:'Костюм', sneakers:'Кроссовки' };
const PROMOS = { 'STREET2026':{d:0.15,t:'p',n:'Скидка 15%'}, 'SAVE10':{d:0.10,t:'p',n:'Скидка 10%'}, 'SAVE20':{d:0.20,t:'p',n:'Скидка 20%'}, 'FREESHIP':{d:500,t:'f',n:'Бесплатная доставка'} };
const WHEEL_PRIZES = ['5%','10%','15%','20%','25%','30%','Попробуй ещё','Бонус'];

/* STATE */
let cart=[], wishlist=[], compare=[], recentlyViewed=[], curProd=null, selSize=null, curImgIdx=0, curPromo=null, ckStep=1, ckDel=500, curPhotos=[], filters={cat:'all',brand:'all',maxPrice:20000,sizes:[],sort:'popular'};
const K={cart:'ss_cart',wl:'ss_wl',cmp:'ss_cmp',rv:'ss_rv',theme:'ss_theme',siteRev:'ss_srev',prodRev:'ss_prev'};

/* UTILS */
const fp=p=>p.toLocaleString('ru-RU')+' ₽';
const esc=t=>{const d=document.createElement('div');d.textContent=t;return d.innerHTML;};
const stars=r=>'★'.repeat(Math.floor(r))+(r%1?'½':'')+'☆'.repeat(5-Math.ceil(r));
const fmtDate=t=>new Date(t).toLocaleDateString('ru-RU',{day:'numeric',month:'long',year:'numeric'});
const ini=n=>n.trim().charAt(0).toUpperCase()||'?';
const avColors=['#EA580C','#059669','#3B82F6','#8B5CF6','#DC2626','#0891B2','#D97706'];
const avColor=n=>{let h=0;for(let i=0;i<n.length;i++)h=n.charCodeAt(i)+((h<<5)-h);return avColors[Math.abs(h)%avColors.length];};
const plural=(n,o,f,m)=>{const a=n%10,b=n%100;if(a===1&&b!==11)return o;if(a>=2&&a<=4&&(b<10||b>=20))return f;return m;};

/* CURSOR */
const dot=document.getElementById('cursorDot'), ring=document.getElementById('cursorRing');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;dot.style.left=mx+'px';dot.style.top=my+'px';});
(function animCursor(){rx+=(mx-rx)*0.15;ry+=(my-ry)*0.15;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(animCursor);})();
document.addEventListener('mousedown',()=>ring.classList.add('click'));
document.addEventListener('mouseup',()=>ring.classList.remove('click'));
document.querySelectorAll('a,button,input,select,textarea,[role="button"]').forEach(el=>{el.addEventListener('mouseenter',()=>ring.classList.add('hover'));el.addEventListener('mouseleave',()=>ring.classList.remove('hover'));});

/* SCROLL */
window.addEventListener('scroll',()=>{
    const st=window.scrollY, dh=document.documentElement.scrollHeight-window.innerHeight;
    document.getElementById('scrollProgress').style.width=(st/dh*100)+'%';
    document.getElementById('header').classList.toggle('scrolled',st>50);
    document.getElementById('bttBtn').classList.toggle('visible',st>500);
    // Parallax hero
    const bg=document.getElementById('heroBg');
    if(bg) bg.style.transform=`translateY(${st*0.3}px)`;
});

/* THEME */
function initTheme(){const t=localStorage.getItem(K.theme)||'light';document.documentElement.setAttribute('data-theme',t);document.getElementById('themeIcon').textContent=t==='dark'?'☀️':'🌙';}
document.getElementById('themeBtn').addEventListener('click',()=>{const c=document.documentElement.getAttribute('data-theme');const n=c==='dark'?'light':'dark';document.documentElement.setAttribute('data-theme',n);localStorage.setItem(K.theme,n);document.getElementById('themeIcon').textContent=n==='dark'?'☀️':'🌙';toast('Тема изменена',n==='dark'?'Тёмная тема':'Светлая тема');});

/* PARTICLES */
(function initParticles(){const c=document.getElementById('particles');if(!c)return;for(let i=0;i<30;i++){const p=document.createElement('div');p.className='particle';p.style.left=Math.random()*100+'%';p.style.animationDuration=(3+Math.random()*5)+'s';p.style.animationDelay=Math.random()*5+'s';p.style.width=p.style.height=(2+Math.random()*4)+'px';c.appendChild(p);}})();

/* TIMER */
(function initTimer(){const end=new Date();end.setDate(end.getDate()+3);end.setHours(23,59,59);setInterval(()=>{const now=new Date(),diff=end-now;if(diff<=0)return;const d=Math.floor(diff/864e5),h=Math.floor(diff%864e5/36e5),m=Math.floor(diff%36e5/6e4),s=Math.floor(diff%6e4/1e3);document.getElementById('tDays').textContent=String(d).padStart(2,'0');document.getElementById('tHours').textContent=String(h).padStart(2,'0');document.getElementById('tMins').textContent=String(m).padStart(2,'0');document.getElementById('tSecs').textContent=String(s).padStart(2,'0');},1000);})();

/* SEARCH */
const searchWrap=document.getElementById('searchWrapper'), searchIn=document.getElementById('searchInput'), searchDrop=document.getElementById('searchDropdown');
document.getElementById('searchToggle').addEventListener('click',e=>{e.stopPropagation();searchWrap.classList.toggle('active');if(searchWrap.classList.contains('active'))setTimeout(()=>searchIn.focus(),100);else{searchIn.value='';searchDrop.classList.remove('has-results');}});
document.addEventListener('click',e=>{if(!searchWrap.contains(e.target)&&e.target!==document.getElementById('searchToggle')){searchWrap.classList.remove('active');searchIn.value='';searchDrop.classList.remove('has-results');}});
let searchTO;
searchIn.addEventListener('input',e=>{clearTimeout(searchTO);const q=e.target.value.trim().toLowerCase();searchTO=setTimeout(()=>{if(q.length<2){searchDrop.classList.remove('has-results');return;}const res=products.filter(p=>p.name.toLowerCase().includes(q)||p.brand.toLowerCase().includes(q)||catNames[p.cat].toLowerCase().includes(q)).slice(0,5);if(!res.length){searchDrop.innerHTML='<div style="padding:2rem;text-align:center;color:var(--text-muted);">Ничего не найдено 😔</div>';searchDrop.classList.add('has-results');return;}searchDrop.innerHTML=res.map(p=>`<div class="search-item" onclick="openProduct('${p.id}');searchWrap.classList.remove('active');"><div class="search-item-img"><img src="${p.imgs[0]}" alt=""></div><div class="search-item-info"><div class="search-item-brand">${p.brand}</div><div class="search-item-name">${p.name}</div><div class="search-item-price">${fp(p.price)}</div></div></div>`).join('');searchDrop.classList.add('has-results');},200);});

/* MOBILE MENU */
const burger=document.getElementById('burgerBtn'), mobNav=document.getElementById('mobileNav');
burger.addEventListener('click',()=>{burger.classList.toggle('active');mobNav.classList.toggle('active');document.body.style.overflow=mobNav.classList.contains('active')?'hidden':'';});
function closeMobile(){burger.classList.remove('active');mobNav.classList.remove('active');document.body.style.overflow='';}

/* FILTERS */
const priceR=document.getElementById('priceRange'), priceV=document.getElementById('priceVal');
priceR.addEventListener('input',e=>{filters.maxPrice=+e.target.value;priceV.textContent=fp(+e.target.value);applyFilters();});
document.getElementById('brandSel').addEventListener('change',e=>{filters.brand=e.target.value;applyFilters();});
document.getElementById('sortSel').addEventListener('change',e=>{filters.sort=e.target.value;applyFilters();});
document.querySelectorAll('.cat-pill').forEach(b=>{b.addEventListener('click',function(){document.querySelectorAll('.cat-pill').forEach(x=>x.classList.remove('active'));this.classList.add('active');filters.cat=this.dataset.cat;applyFilters();});});
document.querySelectorAll('.size-tag').forEach(t=>{t.addEventListener('click',function(){this.classList.toggle('active');const s=this.dataset.size;if(filters.sizes.includes(s))filters.sizes=filters.sizes.filter(x=>x!==s);else filters.sizes.push(s);applyFilters();});});
function clearFilters(){filters={cat:'all',brand:'all',maxPrice:20000,sizes:[],sort:'popular'};document.querySelectorAll('.cat-pill').forEach(b=>b.classList.remove('active'));document.querySelector('.cat-pill[data-cat="all"]').classList.add('active');document.getElementById('brandSel').value='all';document.getElementById('sortSel').value='popular';priceR.value=20000;priceV.textContent='20 000 ₽';document.querySelectorAll('.size-tag').forEach(t=>t.classList.remove('active'));applyFilters();toast('Фильтры сброшены','Показаны все товары');}
function applyFilters(){
    let f=[...products];
    if(filters.cat!=='all')f=f.filter(p=>p.cat===filters.cat);
    if(filters.brand!=='all')f=f.filter(p=>p.brand===filters.brand);
    f=f.filter(p=>p.price<=filters.maxPrice);
    if(filters.sizes.length)f=f.filter(p=>p.sizes.some(s=>filters.sizes.includes(s)));
    switch(filters.sort){case'price-asc':f.sort((a,b)=>a.price-b.price);break;case'price-desc':f.sort((a,b)=>b.price-a.price);break;case'rating':f.sort((a,b)=>b.rating-a.rating);break;case'new':f.sort((a,b)=>(b.isNew?1:0)-(a.isNew?1:0));break;default:f.sort((a,b)=>b.views-a.views);}
    renderProducts(f);
    document.getElementById('prodCount').textContent=`${f.length} ${plural(f.length,'товар','товара','товаров')}`;
}

/* RENDER PRODUCTS */
function renderProducts(prods=products){
    const g=document.getElementById('prodGrid');
    if(!prods.length){g.innerHTML='<div class="no-results"><div class="no-results-icon">😔</div><h3>Ничего не найдено</h3><p>Измените параметры поиска</p><button class="btn btn-primary" style="margin-top:1rem;" onclick="clearFilters()">Сбросить</button></div>';return;}
    g.innerHTML=prods.map(p=>{
        const rd=calcAvgRating(p.id), dr=rd.count?rd.rating:p.rating, dc=rd.count?rd.count:p.reviews;
        const inWl=wishlist.includes(p.id), inCmp=compare.includes(p.id);
        const disc=p.oldPrice?Math.round((1-p.price/p.oldPrice)*100):0;
        let badges='';if(p.badge){const bc=p.badge==='Хит'?'hit':p.badge==='Новинка'?'new':p.badge==='Премиум'?'premium':'hit';badges+=`<span class="p-badge ${bc}">${p.badge}</span>`;}if(p.oldPrice)badges+=`<span class="p-badge sale">-${disc}%</span>`;
        return `<article class="p-card" data-id="${p.id}"><div class="p-card-img"><div class="p-badges">${badges}</div><div class="p-actions"><button class="p-action-btn ${inWl?'active wl':''}" onclick="event.stopPropagation();toggleWl('${p.id}',this)" aria-label="Избранное">${inWl?'❤️':'🤍'}</button><button class="p-action-btn ${inCmp?'active cmp':''}" onclick="event.stopPropagation();toggleCmp('${p.id}',this)" aria-label="Сравнить">⚖️</button><button class="p-action-btn" onclick="event.stopPropagation();openProduct('${p.id}')" aria-label="Просмотр">👁️</button></div>${dc?`<div class="p-rating"><span class="star">★</span>${dr} <span style="color:var(--text-muted);font-size:0.65rem">(${dc})</span></div>`:''}<img src="${p.imgs[0]}" alt="${p.name}" loading="lazy" onerror="this.src='https://via.placeholder.com/500x600'"></div><div class="p-info" onclick="openProduct('${p.id}')"><div class="p-brand">${p.brand}</div><h3 class="p-name">${p.name}</h3><div class="p-meta"><span>👁 ${p.views}</span><span>📦 ${catNames[p.cat]}</span></div><div class="p-footer"><div><div class="p-price ${p.oldPrice?'sale':''}">${fp(p.price)}</div>${p.oldPrice?`<div class="p-price-old">${fp(p.oldPrice)}</div>`:''}</div><button class="add-btn" onclick="event.stopPropagation();quickAdd('${p.id}',this,event)">🛒 В корзину</button></div></div></article>`;
    }).join('');
    const obs=new IntersectionObserver(entries=>{entries.forEach((e,i)=>{if(e.isIntersecting){setTimeout(()=>e.target.classList.add('visible'),i*60);obs.unobserve(e.target);}});},{threshold:0.1});
    g.querySelectorAll('.p-card').forEach(c=>obs.observe(c));
}

function quickAdd(id,btn,e){
    const p=products.find(x=>x.id===id);if(!p)return;
    addToCart(id,p.sizes.find(s=>!p.oos.includes(s))||p.sizes[0]);
    if(e){const img=btn.closest('.p-card').querySelector('.p-card-img img');const r=img.getBoundingClientRect();const cb=document.getElementById('cartBtn');const cr=cb.getBoundingClientRect();const fl=document.createElement('img');fl.className='fly-img';fl.src=img.src;fl.style.left=r.left+r.width/2-40+'px';fl.style.top=r.top+r.height/2-40+'px';document.body.appendChild(fl);requestAnimationFrame(()=>{fl.style.transition='all 0.7s cubic-bezier(0.5,-0.5,1,1)';fl.style.left=cr.left+cr.width/2-40+'px';fl.style.top=cr.top+cr.height/2-40+'px';fl.style.transform='scale(0.1)';fl.style.opacity='0';});setTimeout(()=>fl.remove(),700);}
    const oh=btn.innerHTML;btn.innerHTML='✓ Добавлено';btn.classList.add('added');setTimeout(()=>{btn.innerHTML=oh;btn.classList.remove('added');},1500);
}

/* CART */
function loadCart(){const s=localStorage.getItem(K.cart);if(s)try{cart=JSON.parse(s);}catch(e){cart=[];}renderCart();updateCartCount();}
function saveCart(){localStorage.setItem(K.cart,JSON.stringify(cart));}
function addToCart(id,size){
    const p=products.find(x=>x.id===id);if(!p)return;
    const key=size?`${id}_${size}`:id;const ex=cart.find(i=>i.key===key);
    if(ex)ex.qty++;else cart.push({key,id,name:p.name,brand:p.brand,price:p.price,img:p.imgs[0],size,qty:1});
    saveCart();renderCart();updateCartCount();toast('Добавлено в корзину',p.name,'success');
}
function changeQty(key,d){const i=cart.find(x=>x.key===key);if(!i)return;i.qty+=d;if(i.qty<=0){removeFromCart(key);return;}saveCart();renderCart();updateCartCount();}
function removeFromCart(key){cart=cart.filter(i=>i.key!==key);saveCart();renderCart();updateCartCount();toast('Удалено','Из корзины','warning');}
function updateCartCount(){const el=document.getElementById('cartCount');const t=cart.reduce((s,i)=>s+i.qty,0);el.textContent=t;el.classList.toggle('hidden',t===0);}
function renderCart(){
    const body=document.getElementById('cartBody'),empty=document.getElementById('cartEmpty');
    const subEl=document.getElementById('ciSub'),totEl=document.getElementById('ciTotal'),ckBtn=document.getElementById('ckBtn');
    const cntEl=document.getElementById('ciCount'),discRow=document.getElementById('discRow'),discAmt=document.getElementById('discAmt');
    body.innerHTML='';
    if(!cart.length){body.appendChild(empty);subEl.textContent='0 ₽';totEl.textContent='0 ₽';cntEl.textContent='0';ckBtn.disabled=true;discRow.style.display='none';return;}
    let sub=0,totalItems=cart.reduce((s,i)=>s+i.qty,0);
    cart.forEach(i=>{const it=i.price*i.qty;sub+=it;const el=document.createElement('div');el.className='cart-item';el.innerHTML=`<div class="ci-img"><img src="${i.img}" alt="" onerror="this.src='https://via.placeholder.com/80x100'"></div><div class="ci-info"><div><div class="ci-brand">${i.brand}</div><div class="ci-name">${i.name}</div>${i.size?`<div class="ci-size">Размер: ${i.size}</div>`:''}<div class="ci-price">${fp(it)}</div></div><div class="ci-controls"><button class="qty-btn" onclick="changeQty('${i.key}',-1)">−</button><span class="qty-val">${i.qty}</span><button class="qty-btn" onclick="changeQty('${i.key}',1)">+</button><button class="ci-remove" onclick="removeFromCart('${i.key}')">✕</button></div></div>`;body.appendChild(el);});
    let disc=0;if(curPromo){disc=curPromo.t==='p'?Math.round(sub*curPromo.d):curPromo.d;disc=Math.min(disc,sub);discRow.style.display='flex';discAmt.textContent='-'+fp(disc);}else discRow.style.display='none';
    subEl.textContent=fp(sub);totEl.textContent=fp(sub-disc);cntEl.textContent=totalItems;ckBtn.disabled=false;
}
function openCart(){document.getElementById('cartDrawer').classList.add('active');document.getElementById('cartOverlay').classList.add('active');document.body.style.overflow='hidden';}
function closeCart(){document.getElementById('cartDrawer').classList.remove('active');document.getElementById('cartOverlay').classList.remove('active');document.body.style.overflow='';}

/* PROMO */
function applyPromo(){const code=document.getElementById('promoIn').value.trim().toUpperCase();const ap=document.getElementById('promoApplied');const pt=document.getElementById('promoText');if(PROMOS[code]){curPromo=PROMOS[code];pt.textContent=`✓ ${curPromo.n}`;ap.style.display='flex';document.getElementById('promoIn').value='';renderCart();toast('Промокод применён',curPromo.n,'success');}else if(code)toast('Ошибка','Неверный промокод','error');}
function removePromo(){curPromo=null;document.getElementById('promoApplied').style.display='none';renderCart();toast('Промокод удалён','','warning');}

/* WISHLIST */
function loadWl(){const s=localStorage.getItem(K.wl);if(s)try{wishlist=JSON.parse(s);}catch(e){wishlist=[];}updateWlCount();}
function toggleWl(id,btn){if(wishlist.includes(id)){wishlist=wishlist.filter(i=>i!==id);if(btn){btn.classList.remove('active','wl');btn.innerHTML='🤍';}toast('Убрано из избранного','','warning');}else{wishlist.push(id);if(btn){btn.classList.add('active','wl');btn.innerHTML='❤️';}const p=products.find(x=>x.id===id);toast('Добавлено в избранное',p?p.name:'','success');}localStorage.setItem(K.wl,JSON.stringify(wishlist));updateWlCount();}
function updateWlCount(){const el=document.getElementById('wlCount');el.textContent=wishlist.length;el.classList.toggle('hidden',!wishlist.length);}
function openWl(){const c=document.getElementById('wlContent');if(!wishlist.length)c.innerHTML='<div class="empty-state"><div class="empty-icon">💔</div><p>В избранном пусто</p></div>';else{const items=wishlist.map(id=>products.find(p=>p.id===id)).filter(Boolean);c.innerHTML=`<div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:1rem;">${items.map(p=>`<div class="pm-rel-item" onclick="closeModal('wlModal');openProduct('${p.id}')"><div class="pm-rel-img"><img src="${p.imgs[0]}" alt=""></div><div class="pm-rel-info"><div class="pm-rel-name">${p.brand}</div><div style="font-size:0.75rem;margin-bottom:2px;">${p.name}</div><div class="pm-rel-price">${fp(p.price)}</div></div></div>`).join('')}</div>`;}document.getElementById('wlModal').classList.add('active');document.body.style.overflow='hidden';}

/* COMPARE */
function loadCmp(){const s=localStorage.getItem(K.cmp);if(s)try{compare=JSON.parse(s);}catch(e){compare=[];}updateCmpCount();updateCmpBar();}
function toggleCmp(id,btn){if(compare.includes(id)){compare=compare.filter(i=>i!==id);if(btn)btn.classList.remove('active','cmp');toast('Убрано из сравнения','','warning');}else{if(compare.length>=4){toast('Максимум 4 товара','','warning');return;}compare.push(id);if(btn)btn.classList.add('active','cmp');toast('Добавлено в сравнение','','success');}localStorage.setItem(K.cmp,JSON.stringify(compare));updateCmpCount();updateCmpBar();}
function updateCmpCount(){const el=document.getElementById('cmpCount');el.textContent=compare.length;el.classList.toggle('hidden',!compare.length);}
function updateCmpBar(){document.getElementById('cmpBarText').textContent=`Выбрано: ${compare.length}`;document.getElementById('cmpBar').classList.toggle('visible',compare.length>0);}
function clearCompare(){compare=[];localStorage.setItem(K.cmp,JSON.stringify(compare));updateCmpCount();updateCmpBar();renderProducts();toast('Сравнение очищено','','warning');}
function openCompare(){const c=document.getElementById('cmpContent');if(compare.length<2)c.innerHTML='<div class="empty-state"><div class="empty-icon">⚖️</div><p>Добавьте минимум 2 товара</p></div>';else{const items=compare.map(id=>products.find(p=>p.id===id)).filter(Boolean);const specs=['Материал','Сезон','Страна'];c.innerHTML=`<div style="overflow-x:auto;"><table style="width:100%;border-collapse:collapse;min-width:600px;"><thead><tr><th style="text-align:left;padding:12px;border-bottom:2px solid var(--border);">Характеристика</th>${items.map(p=>`<th style="text-align:center;padding:12px;border-bottom:2px solid var(--border);width:25%;"><img src="${p.imgs[0]}" style="width:100%;height:140px;object-fit:cover;border-radius:8px;margin-bottom:8px;"><div style="font-size:0.75rem;color:var(--text-muted);">${p.brand}</div><div style="font-weight:700;">${p.name}</div></th>`).join('')}</tr></thead><tbody><tr><td style="padding:10px;font-weight:600;">Цена</td>${items.map(p=>`<td style="padding:10px;text-align:center;font-weight:700;color:var(--accent);">${fp(p.price)}</td>`).join('')}</tr><tr><td style="padding:10px;font-weight:600;">Рейтинг</td>${items.map(p=>`<td style="padding:10px;text-align:center;color:#F59E0B;">${stars(p.rating)} ${p.rating}</td>`).join('')}</tr><tr><td style="padding:10px;font-weight:600;">Размеры</td>${items.map(p=>`<td style="padding:10px;text-align:center;font-size:0.8rem;">${p.sizes.join(', ')}</td>`).join('')}</tr>${specs.map(sp=>`<tr><td style="padding:10px;font-weight:600;">${sp}</td>${items.map(p=>`<td style="padding:10px;text-align:center;font-size:0.8rem;">${p.specs[sp]||'—'}</td>`).join('')}</tr>`).join('')}</tbody></table></div>`;}document.getElementById('cmpModal').classList.add('active');document.body.style.overflow='hidden';}

/* RECENTLY VIEWED */
function loadRv(){const s=localStorage.getItem(K.rv);if(s)try{recentlyViewed=JSON.parse(s);}catch(e){recentlyViewed=[];}}
function addRv(id){recentlyViewed=recentlyViewed.filter(i=>i!==id);recentlyViewed.unshift(id);recentlyViewed=recentlyViewed.slice(0,8);localStorage.setItem(K.rv,JSON.stringify(recentlyViewed));}
function openRv(e){if(e)e.preventDefault();const c=document.getElementById('rvContent');if(!recentlyViewed.length)c.innerHTML='<div class="empty-state"><div class="empty-icon">👀</div><p>Вы ещё ничего не смотрели</p></div>';else{const items=recentlyViewed.map(id=>products.find(p=>p.id===id)).filter(Boolean);c.innerHTML=`<div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:1rem;">${items.map(p=>`<div class="pm-rel-item" onclick="closeModal('rvModal');openProduct('${p.id}')"><div class="pm-rel-img"><img src="${p.imgs[0]}" alt=""></div><div class="pm-rel-info"><div class="pm-rel-name">${p.brand}</div><div style="font-size:0.75rem;margin-bottom:2px;">${p.name}</div><div class="pm-rel-price">${fp(p.price)}</div></div></div>`).join('')}</div>`;}document.getElementById('rvModal').classList.add('active');document.body.style.overflow='hidden';}

/* PRODUCT MODAL */
function openProduct(id){
    const p=products.find(x=>x.id===id);if(!p)return;
    addRv(id);p.views=(p.views||0)+1;
    curProd=p;selSize=null;curImgIdx=0;
    const rd=calcAvgRating(id),dr=rd.count?rd.rating:p.rating,dc=rd.count?rd.count:p.reviews;
    const inWl=wishlist.includes(id);
    const specsH=Object.entries(p.specs).map(([k,v])=>`<div class="spec-row"><span class="spec-label">${k}</span><span class="spec-val">${v}</span></div>`).join('');
    const sizesH=p.sizes.map(s=>{const oos=p.oos.includes(s);return`<button class="size-opt ${oos?'oos':''}" data-size="${s}" ${oos?'disabled':''} onclick="selSizeFn('${s}')">${s}</button>`;}).join('');
    const related=products.filter(x=>x.cat===p.cat&&x.id!==p.id).slice(0,3);
    const relH=related.map(r=>`<div class="pm-rel-item" onclick="openProduct('${r.id}')"><div class="pm-rel-img"><img src="${r.imgs[0]}" alt="" onerror="this.src='https://via.placeholder.com/200x120'"></div><div class="pm-rel-info"><div class="pm-rel-name">${r.brand}</div><div style="font-size:0.75rem;margin-bottom:2px;">${r.name}</div><div class="pm-rel-price">${fp(r.price)}</div></div></div>`).join('');
    const inst=Math.round(p.price/12);
    const watching=Math.floor(Math.random()*20)+5;
    
    document.getElementById('prodModalContent').innerHTML=`
        <button class="modal-close" onclick="closeModal('prodModal')">×</button>
        <div class="pm-grid">
            <div class="pm-gallery">
                <div class="pm-main-img"><img src="${p.imgs[0]}" alt="${p.name}" id="pmMainImg" onerror="this.src='https://via.placeholder.com/600x700'"></div>
                <div class="pm-thumbs">${p.imgs.map((img,i)=>`<div class="pm-thumb ${i===0?'active':''}" onclick="changePmImg(${i})"><img src="${img}" alt="" onerror="this.src='https://via.placeholder.com/100x80'"></div>`).join('')}</div>
            </div>
            <div class="pm-details">
                <div><div class="pm-brand">${p.brand}</div><h1 class="pm-name">${p.name}</h1><div class="pm-meta"><span>👁 ${p.views} просмотров</span><span>📦 ${catNames[p.cat]}</span></div></div>
                <div class="pm-rating"><span class="stars">${stars(dr)}</span><span>${dr}</span><span style="color:var(--text-secondary)">(${dc} отзывов)</span></div>
                <div class="pm-price">${fp(p.price)}${p.oldPrice?`<span class="old">${fp(p.oldPrice)}</span>`:''}</div>
                <div class="pm-installment">💳 В рассрочку от ${fp(inst)}/мес</div>
                <div class="pm-watching">🔥 Сейчас смотрят ${watching} человек</div>
                <div class="pm-tabs">
                    <button class="pm-tab active" onclick="switchPmTab(this,'desc')">Описание</button>
                    <button class="pm-tab" onclick="switchPmTab(this,'specs')">Характеристики</button>
                    <button class="pm-tab" onclick="switchPmTab(this,'rev')">Отзывы</button>
                </div>
                <div class="pm-tab-content active" data-tab="desc"><p class="pm-desc">${p.desc}</p></div>
                <div class="pm-tab-content" data-tab="specs"><div class="specs-table">${specsH}</div><button class="size-guide-link" style="margin-top:10px;" onclick="toast('Размерная сетка','S:44-46 M:48-50 L:50-52 XL:52-54')">📏 Таблица размеров</button></div>
                <div class="pm-tab-content" data-tab="rev"><div id="pmSpecRev"></div></div>
                <div class="size-sel"><div class="size-sel-label">Размер:<button class="size-guide-link" onclick="toast('Подбор размера','S:44-46 M:48-50 L:50-52 XL:52-54')">📏 Подобрать</button></div><div class="size-opts">${sizesH}</div></div>
                <div class="stock-status">✓ В наличии · Отправка сегодня</div>
                <div class="pm-actions"><button class="pm-add-btn" id="pmAddBtn" onclick="pmAddToCart()" disabled>Выберите размер</button><button class="pm-wl-btn ${inWl?'active':''}" onclick="toggleWl('${p.id}',this)">${inWl?'❤️':'🤍'}</button></div>
                <button class="pm-ar-btn" onclick="toast('AR Примерка','Функция доступна в мобильном приложении 📱')">📱 Виртуальная примерка (AR)</button>
                ${related.length?`<div class="pm-related"><div class="pm-related-title">Похожие товары</div><div class="pm-related-grid">${relH}</div></div>`:''}
            </div>
        </div>`;
    document.getElementById('prodModal').classList.add('active');document.body.style.overflow='hidden';
    renderPmSpecRev(id);
}
function switchPmTab(btn,tab){document.querySelectorAll('.pm-tab').forEach(t=>t.classList.remove('active'));document.querySelectorAll('.pm-tab-content').forEach(c=>c.classList.remove('active'));btn.classList.add('active');document.querySelector(`.pm-tab-content[data-tab="${tab}"]`).classList.add('active');}
function changePmImg(i){if(!curProd)return;curImgIdx=i;document.getElementById('pmMainImg').src=curProd.imgs[i];document.querySelectorAll('.pm-thumb').forEach((t,idx)=>t.classList.toggle('active',idx===i));}
function selSizeFn(s){selSize=s;document.querySelectorAll('.size-opt').forEach(b=>b.classList.toggle('active',b.dataset.size===s));const btn=document.getElementById('pmAddBtn');btn.disabled=false;btn.textContent='Добавить в корзину';}
function pmAddToCart(){if(!curProd||!selSize)return;addToCart(curProd.id,selSize);const btn=document.getElementById('pmAddBtn');const ot=btn.textContent;btn.textContent='✓ Добавлено!';btn.style.background='var(--success)';setTimeout(()=>{btn.textContent=ot;btn.style.background='';},1500);}

/* REVIEWS */
function loadRev(key){const s=localStorage.getItem(key);if(!s)return[];try{return JSON.parse(s);}catch(e){return[];}}
function saveRev(key,r){localStorage.setItem(key,JSON.stringify(r));}
function sortRev(r,type){const s=[...r];switch(type){case'new':s.sort((a,b)=>b.date-a.date);break;case'high':s.sort((a,b)=>b.rating-a.rating||b.date-a.date);break;case'low':s.sort((a,b)=>a.rating-b.rating||b.date-a.date);break;}return s;}
function voteRev(key,id,type,btn){const revs=loadRev(key);const r=revs.find(x=>x.id===id);if(!r)return;if(!r.helpful)r.helpful=0;if(!r.notHelpful)r.notHelpful=0;const uv=localStorage.getItem(`v_${id}`);if(uv){if(uv===type){if(type==='helpful')r.helpful--;else r.notHelpful--;localStorage.removeItem(`v_${id}`);}else{if(type==='helpful'){r.helpful++;r.notHelpful--;}else{r.helpful--;r.notHelpful++;}localStorage.setItem(`v_${id}`,type);}}else{if(type==='helpful')r.helpful++;else r.notHelpful++;localStorage.setItem(`v_${id}`,type);}saveRev(key,revs);if(key===K.siteRev)renderSiteRev();else renderProdRev();}
function revCard(r,showProd=false){const p=showProd?products.find(x=>x.id===r.productId):null;const tag=p?`<div class="rev-tag">${p.brand} · ${p.name}</div>`:'';const uv=localStorage.getItem(`v_${r.id}`);const key=showProd?K.prodRev:K.siteRev;return`<div class="rev-card"><div class="rev-head"><div class="rev-avatar" style="background:${avColor(r.author)}">${ini(r.author)}</div><div><div class="rev-author">${esc(r.author)}</div><div class="rev-date">${fmtDate(r.date)}</div></div></div><div class="rev-stars">${stars(r.rating)}</div>${tag}<div class="rev-text">${esc(r.text)}</div><div class="rev-votes"><button class="vote-btn ${uv==='helpful'?'active helpful':''}" onclick="voteRev('${key}','${r.id}','helpful',this)">👍 <span>${r.helpful||0}</span></button><button class="vote-btn ${uv==='not-helpful'?'active not-helpful':''}" onclick="voteRev('${key}','${r.id}','not-helpful',this)">👎 <span>${r.notHelpful||0}</span></button></div></div>`;}
function renderSiteRev(){const l=document.getElementById('siteRevList');const s=document.getElementById('siteSort').value;const revs=sortRev(loadRev(K.siteRev),s);if(!revs.length){l.innerHTML='<div class="empty-state"><div class="empty-icon">💬</div><p>Пока нет отзывов</p></div>';return;}l.innerHTML=revs.map(r=>revCard(r,false)).join('');}
function renderProdRev(){const l=document.getElementById('prodRevList');const s=document.getElementById('prodSort').value;const fid=document.getElementById('prodFilter').value;let revs=loadRev(K.prodRev);if(fid!=='all')revs=revs.filter(r=>r.productId===fid);const sorted=sortRev(revs,s);if(!sorted.length){l.innerHTML='<div class="empty-state"><div class="empty-icon">💬</div><p>Пока нет отзывов</p></div>';return;}l.innerHTML=sorted.map(r=>revCard(r,true)).join('');}
function renderPmSpecRev(id){const c=document.getElementById('pmSpecRev');if(!c)return;const revs=loadRev(K.prodRev).filter(r=>r.productId===id);if(!revs.length){c.innerHTML='<div class="empty-state"><p>Нет отзывов об этом товаре</p></div>';return;}c.innerHTML=sortRev(revs,'new').slice(0,3).map(r=>revCard(r,false)).join('');}
function calcAvgRating(id){const revs=loadRev(K.prodRev).filter(r=>r.productId===id);if(!revs.length)return{rating:0,count:0};const sum=revs.reduce((a,r)=>a+r.rating,0);return{rating:(sum/revs.length).toFixed(1),count:revs.length};}

/* CHECKOUT */
function openCheckout(){closeCart();ckStep=1;updateCkSteps();document.getElementById('ckModal').classList.add('active');document.body.style.overflow='hidden';updateCkTotals();}
function updateCkSteps(){document.querySelectorAll('.ck-step').forEach(s=>{const n=+s.dataset.step;s.classList.toggle('active',n===ckStep);s.classList.toggle('done',n<ckStep);});document.querySelectorAll('.ck-step-content').forEach(c=>c.classList.toggle('active',+c.dataset.step===ckStep));document.getElementById('ckBack').style.display=ckStep===1?'none':'block';document.getElementById('ckNext').textContent=ckStep===3?'Оплатить →':'Далее →';}
function ckNext(){if(ckStep===3){closeModal('ckModal');cart=[];saveCart();renderCart();updateCartCount();curPromo=null;document.getElementById('promoApplied').style.display='none';toast('Заказ оформлен! 🎉','Спасибо за покупку! Мы свяжемся с вами','success');return;}if(ckStep===1){const n=document.getElementById('ckName').value.trim(),ph=document.getElementById('ckPhone').value.trim(),em=document.getElementById('ckEmail').value.trim();if(!n||!ph||!em){toast('Заполните все поля','Это обязательно','error');return;}}ckStep++;updateCkSteps();}
function ckPrev(){if(ckStep>1){ckStep--;updateCkSteps();}}
function updateCkTotals(){const sub=cart.reduce((s,i)=>s+i.price*i.qty,0);let disc=0;if(curPromo){disc=curPromo.t==='p'?Math.round(sub*curPromo.d):curPromo.d;disc=Math.min(disc,sub);}const tot=sub-disc+ckDel;document.getElementById('ckSub').textContent=fp(sub);document.getElementById('ckDel').textContent=ckDel===0?'Бесплатно':fp(ckDel);document.getElementById('ckTotal').textContent=fp(tot);const dr=document.getElementById('ckDiscRow');if(disc>0){dr.style.display='flex';document.getElementById('ckDisc').textContent='-'+fp(disc);}else dr.style.display='none';}
document.querySelectorAll('.del-opt').forEach(o=>{o.addEventListener('click',function(){document.querySelectorAll('.del-opt').forEach(x=>x.classList.remove('active'));this.classList.add('active');ckDel=+this.dataset.price;updateCkTotals();});});
document.querySelectorAll('.pay-opt').forEach(o=>{o.addEventListener('click',function(){document.querySelectorAll('.pay-opt').forEach(x=>x.classList.remove('active'));this.classList.add('active');});});

/* WHEEL */
let wheelSpinning=false;
function spinWheel(){
    if(wheelSpinning)return;
    const saved=localStorage.getItem('ss_wheel_used');
    if(saved){toast('Вы уже крутили','Приходите завтра!','warning');return;}
    wheelSpinning=true;
    document.getElementById('spinBtn').disabled=true;
    const deg=1440+Math.floor(Math.random()*360);
    document.getElementById('wheelDisc').style.transform=`rotate(${deg}deg)`;
    setTimeout(()=>{
        wheelSpinning=false;
        localStorage.setItem('ss_wheel_used',Date.now());
        const prize=WHEEL_PRIZES[Math.floor(Math.random()*WHEEL_PRIZES.length)];
        const res=document.getElementById('wheelResult');
        res.textContent=`🎉 Ваш приз: ${prize}!`;
        res.classList.add('show');
        toast('Поздравляем!',`Вы выиграли ${prize}`,'success');
        if(prize!=='Попробуй ещё'&&prize!=='Бонус'){
            const code='WHEEL'+Math.floor(Math.random()*1000);
            setTimeout(()=>toast('Промокод',`Используйте: SAVE10 или SAVE20`,'info'),1500);
        }
    },4000);
}

/* TOAST */
function toast(title,msg='',type='success'){
    const c=document.getElementById('toastWrap');
    const t=document.createElement('div');t.className=`toast ${type}`;
    const icons={success:'✓',error:'✕',warning:'⚠️',info:'ℹ️'};
    t.innerHTML=`<div class="toast-icon">${icons[type]||'✓'}</div><div><div class="toast-title">${title}</div>${msg?`<div class="toast-msg">${msg}</div>`:''}</div>`;
    c.appendChild(t);setTimeout(()=>t.classList.add('show'),50);
    setTimeout(()=>{t.classList.remove('show');setTimeout(()=>t.remove(),400);},3500);
}

/* MODAL HELPERS */
function closeModal(id){document.getElementById(id).classList.remove('active');document.body.style.overflow='';}
function closePhotoModal(){document.getElementById('photoModal').classList.remove('active');}
function subscribe(e){e.preventDefault();toast('Подписка оформлена! 📧','Промокод -10% отправлен на почту','success');e.target.reset();}

/* INIT */
document.addEventListener('DOMContentLoaded',()=>{
    initTheme();loadCart();loadWl();loadCmp();loadRv();populateSelects();
    setTimeout(()=>{applyFilters();renderSiteRev();renderProdRev();},100);
    document.getElementById('siteSort').addEventListener('change',renderSiteRev);
    document.getElementById('prodSort').addEventListener('change',renderProdRev);
    document.getElementById('prodFilter').addEventListener('change',renderProdRev);
    document.querySelectorAll('.rev-tab').forEach(t=>{t.addEventListener('click',function(){document.querySelectorAll('.rev-tab').forEach(x=>x.classList.remove('active'));this.classList.add('active');if(this.dataset.tab==='site'){document.getElementById('siteRevBlock').style.display='block';document.getElementById('prodRevBlock').style.display='none';}else{document.getElementById('siteRevBlock').style.display='none';document.getElementById('prodRevBlock').style.display='block';}});});
    document.getElementById('siteRevForm').addEventListener('submit',function(e){e.preventDefault();const fd=new FormData(this);const r={id:'s_'+Date.now(),author:fd.get('author').trim(),rating:+fd.get('rating'),text:fd.get('text').trim(),date:Date.now(),helpful:0,notHelpful:0};if(!r.author||!r.text||!r.rating)return;const revs=loadRev(K.siteRev);revs.push(r);saveRev(K.siteRev,revs);this.reset();renderSiteRev();toast('Отзыв опубликован!','Спасибо','success');});
    document.getElementById('prodRevForm').addEventListener('submit',function(e){e.preventDefault();const fd=new FormData(this);const r={id:'p_'+Date.now(),author:fd.get('author').trim(),productId:fd.get('productId'),rating:+fd.get('rating'),text:fd.get('text').trim(),date:Date.now(),helpful:0,notHelpful:0};if(!r.author||!r.text||!r.rating||!r.productId)return;const revs=loadRev(K.prodRev);revs.push(r);saveRev(K.prodRev,revs);this.reset();renderProdRev();applyFilters();toast('Отзыв опубликован!','Спасибо','success');});
});

document.getElementById('cartBtn').addEventListener('click',openCart);
document.getElementById('cartClose').addEventListener('click',closeCart);
document.getElementById('cartOverlay').addEventListener('click',closeCart);
document.getElementById('wlBtn').addEventListener('click',openWl);
document.getElementById('cmpBtn').addEventListener('click',openCompare);
document.getElementById('bttBtn').addEventListener('click',()=>window.scrollTo({top:0,behavior:'smooth'}));
document.addEventListener('keydown',e=>{if(e.key==='Escape'){closeCart();closeModal('prodModal');closeModal('wlModal');closeModal('cmpModal');closeModal('rvModal');closeModal('ckModal');closePhotoModal();}});
['prodModal','wlModal','cmpModal','rvModal','ckModal','photoModal'].forEach(id=>{document.getElementById(id).addEventListener('click',function(e){if(e.target===this)closeModal(id);});});

function populateSelects(){const fs=document.getElementById('prodSel');const ff=document.getElementById('prodFilter');products.forEach(p=>{const o1=document.createElement('option');o1.value=p.id;o1.textContent=`${p.brand} — ${p.name}`;fs.appendChild(o1);const o2=document.createElement('option');o2.value=p.id;o2.textContent=`${p.brand} — ${p.name}`;ff.appendChild(o2);});}
</script>
</body>
</html>
