<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Afunnytime Party Rentals | Conroe, TX</title>
    <style>
        :root {
            --primary-color: #ff6b6b;
            --secondary-color: #4ecdc4;
            --text-color: #333;
            --bg-light: #f9f9f9;
        }

        body { font-family: 'Segoe UI', Tahoma, sans-serif; margin: 0; color: var(--text-color); line-height: 1.6; }
        header { background: #fff; padding: 1rem 2rem; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 2px 5px rgba(0,0,0,0.1); position: sticky; top: 0; z-index: 1000; }
        .logo { font-size: 1.4rem; font-weight: bold; color: var(--primary-color); text-decoration: none; }
        nav a { text-decoration: none; color: var(--text-color); margin-left: 1.5rem; font-weight: 500; }
        .hero { background: linear-gradient(135deg, var(--primary-color) 0%, #ff8e8e 100%); color: white; padding: 60px 2rem; text-align: center; }
        .hero h1 { font-size: 2.5rem; margin-bottom: 0.5rem; }
        .hero p { font-size: 1.2rem; margin-bottom: 1.5rem; }
        .btn { display: inline-block; padding: 12px 30px; background: white; color: var(--primary-color); text-decoration: none; border-radius: 50px; font-weight: bold; transition: transform 0.2s; }
        .services { padding: 50px 2rem; background: var(--bg-light); }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1.5rem; max-width: 1000px; margin: 0 auto; }
        .card { background: white; padding: 1.5rem; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.05); text-align: center; }
        .info-box { background: #fff; padding: 2rem; text-align: center; border-top: 5px solid var(--secondary-color); }
        .contact { padding: 50px 2rem; max-width: 600px; margin: 0 auto; }
        form { display: flex; flex-direction: column; gap: 1rem; }
        input, textarea { padding: 10px; border: 1px solid #ddd; border-radius: 5px; }
        footer { background: #333; color: white; padding: 2rem; text-align: center; }
    </style>
</head>
<body>

    <header>
        <a href="#" class="logo">Afunnytime Party Rentals</a>
        <nav>
            <a href="#servicios">Servicios</a>
            <a href="#contacto">Contacto</a>
        </nav>
    </header>

    <section class="hero">
        <h1>¡Diversión Asegurada!</h1>
        <p>Afunnytime Party Rentals - Conroe, TX 77385</p>
        <a href="#contacto" class="btn">Solicitar Cotización</a>
    </section>

    <section class="info-box">
        <h3>🚚 Entrega Gratuita</h3>
        <p>Ofrecemos entrega gratuita hasta en un radio de <strong>10 millas</strong> desde nuestra ubicación en Conroe, TX.</p>
    </section>

    <section id="servicios" class="services">
        <h2 style="text-align:center;">Nuestro Inventario</h2>
        <div class="grid">
            <div class="card"><h3>🏰 Bouncy Castles</h3></div>
            <div class="card"><h3>💧 Wet/Dry Combos</h3></div>
            <div class="card"><h3>🎢 Wet/Dry Slides</h3></div>
            <div class="card"><h3>🪑 Tables & Chairs</h3></div>
            <div class="card"><h3>🎪 Party Tents</h3></div>
            <div class="card"><h3>🍿 Concession Stands</h3></div>
        </div>
    </section>

    <section id="contacto" class="contact">
        <h2 style="text-align:center;">Contáctanos</h2>
        <p style="text-align:center;">Tel: <strong>281-889-6255</strong> | Email: <strong>partyjumphouston@gmail.com</strong></p>
        <form action="https://formspree.io/f/TU_ID_DE_FORMSPREE" method="POST">
            <input type="text" name="name" placeholder="Tu Nombre" required>
            <input type="email" name="_replyto" placeholder="Tu Email" required>
            <textarea name="message" rows="4" placeholder="¿Qué servicios necesitas y para qué fecha?"></textarea>
            <button type="submit" class="btn" style="background:var(--primary-color); color:white; border:none; cursor:pointer;">Enviar Mensaje</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2026 Afunnytime Party Rentals - Conroe, TX 77385</p>
    </footer>
</body>
</html>
