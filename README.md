<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>F&S Gaming World</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #0a0a0f;
    color: white;
}

/* HERO SECTION */
.hero {
    background: url('banner.jpg') no-repeat center center/cover;
    height: 80vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
}

.hero h1 {
    font-size: 4rem;
    text-shadow: 0 0 20px #00aaff;
}

/* ABOUT */
.about {
    padding: 50px;
    background: #111;
    text-align: center;
}

.about h2 {
    font-size: 2.5rem;
    color: #00aaff;
}

/* SOCIAL LINKS */
.social {
    text-align: center;
    padding: 40px;
}

.social a {
    margin: 15px;
    font-size: 1.5rem;
    color: #00ffea;
    text-decoration: none;
    transition: 0.3s;
}

.social a:hover {
    color: #ffaa00;
    text-shadow: 0 0 10px #ffaa00;
}

/* GAMES */
.games {
    padding: 50px;
    background: #0f0f17;
}

.games h2 {
    text-align: center;
    font-size: 2.5rem;
    color: #00aaff;
}

.game-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    padding: 20px;
}

.game-card {
    background: #1a1a27;
    padding: 20px;
    border-radius: 10px;
    text-align: center;
    transition: 0.3s;
}

.game-card:hover {
    transform: scale(1.05);
    box-shadow: 0 0 20px #00aaff;
}

/* CONTACT */
.contact {
    padding: 50px;
    background: #111;
}

.contact h2 {
    text-align: center;
    font-size: 2.5rem;
    color: #00aaff;
}

form {
    max-width: 500px;
    margin: auto;
}

input, textarea {
    width: 100%;
    padding: 15px;
    margin: 10px 0;
    border-radius: 5px;
    border: none;
}

button {
    width: 100%;
    padding: 15px;
    background: #00aaff;
    border: none;
    border-radius: 5px;
    font-size: 1.2rem;
    color: black;
    cursor: pointer;
}

button:hover {
    background: #ffaa00;
}

</style>
</head>
<body>

<div class="hero">
    <h1>F&S Gaming World</h1>
</div>

<div class="about">
    <h2>About Us</h2>
    <p>Welcome to F&S Gaming World — your home for gameplay, streams, reviews, and pure entertainment.</p>
</div>

<div class="social">
    <h2>Follow Us</h2>
    <a href="#">YouTube</a>
    <a href="#">Instagram</a>
    <a href="#">Discord</a>
</div>

<div class="games">
    <h2>Featured Games</h2>
    <div class="game-grid">
        <div class="game-card">PUBG</div>
        <div class="game-card">Free Fire</div>
        <div class="game-card">GTA V</div>
        <div class="game-card">Call of Duty</div>
    </div>
</div>

<div class="contact">
    <h2>Contact Us</h2>
    <form>
        <input type="text" placeholder="Your Name">
        <input type="email" placeholder="Your Email">
        <textarea placeholder="Your Message"></textarea>
        <button>Send Message</button>
    </form>
</div>

</body>
</html>
