<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <!-- Configurações básicas de codificação e responsividade -->
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DS Eletricista | Serviços Elétricos em Brasília-DF</title>
  <meta
    name="description"
    content="DS Eletricista em Brasília-DF: serviços elétricos prediais, residenciais e industriais com Técnico em Eletrotécnica, NR-10, NR-35, padrão NBR 5410 e mais de 10 anos de experiência."
  />

  <style>
    /* Variáveis de tema: azul-marinho escuro (#0f172a) e dourado/âmbar elétrico (#eab308) */
    :root {
      --navy-950: #070d1a;
      --navy-900: #0f172a;
      --navy-800: #1e293b;
      --navy-700: #334155;
      --amber-500: #eab308;
      --amber-600: #ca8a04;
      --amber-400: #facc15;
      --amber-soft: rgba(234, 179, 8, 0.14);
      --bg-page: #f1f5f9;
      --bg-card: #ffffff;
      --text-main: #1e293b;
      --text-muted: #475569;
      --text-subtle: #64748b;
      --border-light: #e2e8f0;
      --shadow-sm: 0 2px 10px rgba(15, 23, 42, 0.05);
      --shadow-md: 0 10px 25px rgba(15, 23, 42, 0.08);
      --radius-sm: 8px;
      --radius-md: 14px;
      --radius-lg: 20px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.65;
      -webkit-font-smoothing: antialiased;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: 100%;
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* Barra superior de navegação limpa */
    .topbar {
      background-color: var(--navy-950);
      color: #ffffff;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      position: sticky;
      top: 0;
      z-index: 50;
      backdrop-filter: blur(8px);
    }

    .topbar-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      min-height: 68px;
      gap: 16px;
      flex-wrap: wrap;
    }

    .brand {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      font-size: 1.15rem;
      letter-spacing: -0.3px;
      color: #ffffff;
    }

    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background-color: var(--amber-500);
      color: var(--navy-950);
      display: grid;
      place-items: center;
      font-size: 1.1rem;
      font-weight: 900;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 20px;
      font-size: 0.92rem;
      color: #cbd5e1;
      flex-wrap: wrap;
    }

    .nav-links a:hover {
      color: var(--amber-400);
    }

    .nav-cta {
      background-color: var(--amber-500);
      color: var(--navy-950) !important;
      font-weight: 700;
      padding: 8px 14px;
      border-radius: var(--radius-sm);
      font-size: 0.88rem;
      transition: background-color 0.2s ease;
    }

    .nav-cta:hover {
      background-color: var(--amber-400);
    }

    /* Cabeçalho / Hero */
    .hero {
      background: radial-gradient(circle at top right, rgba(234, 179, 8, 0.14), transparent 45%),
                  linear-gradient(145deg, var(--navy-950) 0%, var(--navy-900) 55%, var(--navy-800) 100%);
      color: #ffffff;
      padding: 64px 0 58px;
      border-bottom: 4px solid var(--amber-500);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.45fr 0.85fr;
      gap: 32px;
      align-items: center;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background-color: var(--amber-soft);
      color: var(--amber-400);
      border: 1px solid rgba(234, 179, 8, 0.45);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.84rem;
      font-weight: 700;
      margin-bottom: 18px;
    }

    .hero h1 {
      font-size: clamp(2.1rem, 4.4vw, 3.1rem);
      line-height: 1.15;
      font-weight: 800;
      letter-spacing: -0.6px;
      margin-bottom: 16px;
    }

    .hero h1 span {
      color: var(--amber-500);
    }

    .hero-subtitle {
      font-size: 1.06rem;
      color: #cbd5e1;
      max-width: 640px;
      margin-bottom: 24px;
    }

    .hero-highlights {
      display: flex;
      flex-wrap: wrap;
      gap: 12px 22px;
      margin-bottom: 28px;
      font-size: 0.92rem;
      color: #e2e8f0;
    }

    .hero-highlights span::before {
      content: "✓ ";
      color: var(--amber-400);
      font-weight: 800;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      align-items: center;
    }

    .btn-primary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      background-color: var(--amber-500);
      color: var(--navy-950);
      font-weight: 800;
      font-size: 1rem;
      padding: 15px 26px;
      border-radius: var(--radius-sm);
      box-shadow: 0 8px 20px rgba(234, 179, 8, 0.25);
      transition: transform 0.15s ease, background-color 0.2s ease;
    }

    .btn-primary:hover {
      background-color: var(--amber-400);
      transform: translateY(-2px);
    }

    .btn-secondary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 14px 20px;
      border-radius: var(--radius-sm);
      border: 1px solid rgba(255, 255, 255, 0.22);
      color: #f8fafc;
      font-weight: 600;
      font-size: 0.95rem;
      transition: background-color 0.2s ease, border-color 0.2s ease;
    }

    .btn-secondary:hover {
      background-color: rgba(255, 255, 255, 0.08);
      border-color: var(--amber-400);
    }

    /* Cartão de destaque lateral no Hero */
    .hero-panel {
      background-color: rgba(15, 23, 42, 0.78);
      border: 1px solid rgba(234, 179, 8, 0.3);
      border-radius: var(--radius-md);
      padding: 24px;
      box-shadow: var(--shadow-md);
    }

    .hero-panel-title {
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 0.8px;
      color: var(--amber-400);
      font-weight: 700;
      margin-bottom: 14px;
    }

    .hero-stat {
      padding: 12px 0;
      border-bottom: 1px solid rgba(255, 255, 255, 0.09);
    }

    .hero-stat:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }

    .hero-stat strong {
      display: block;
      font-size: 1.25rem;
      color: #ffffff;
    }

    .hero-stat small {
      color: #94a3b8;
      font-size: 0.88rem;
    }

    /* Seções principais */
    section.section {
      padding: 64px 0;
    }

    .section-header {
      margin-bottom: 34px;
    }

    .section-kicker {
      display: inline-block;
      font-size: 0.82rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--amber-600);
      margin-bottom: 8px;
    }

    .section-title {
      font-size: clamp(1.65rem, 3vw, 2.2rem);
      color: var(--navy-900);
      font-weight: 800;
      letter-spacing: -0.4px;
      margin-bottom: 10px;
    }

    .section-desc {
      color: var(--text-muted);
      max-width: 720px;
      font-size: 1rem;
    }

    /* Grid de Serviços Elétricos */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 20px;
    }

    .service-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-light);
      border-top: 4px solid var(--navy-900);
      border-radius: var(--radius-md);
      padding: 24px;
      box-shadow: var(--shadow-sm);
      transition: transform 0.2s ease, border-top-color 0.2s ease, box-shadow 0.2s ease;
    }

    .service-card:hover {
      transform: translateY(-3px);
      border-top-color: var(--amber-500);
      box-shadow: var(--shadow-md);
    }

    .service-icon {
      width: 42px;
      height: 42px;
      border-radius: 10px;
      background-color: var(--amber-soft);
      color: var(--navy-900);
      border: 1px solid rgba(234, 179, 8, 0.45);
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 1rem;
      margin-bottom: 14px;
    }

    .service-card h3 {
      color: var(--navy-900);
      font-size: 1.12rem;
      margin-bottom: 8px;
    }

    .service-card p {
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    .electric-only-note {
      margin-top: 22px;
      background-color: var(--navy-9

