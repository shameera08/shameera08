<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>

<title>Shameera Gurusheed Z | Co-Founder @ Citizen AI</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Outfit:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Outfit',sans-serif;
    scroll-behavior:smooth;
}

body{
    background:#03120D;
    background-image:
        radial-gradient(ellipse 120% 60% at 10% 0%, rgba(20,110,80,0.35), transparent 60%),
        radial-gradient(ellipse 90% 50% at 100% 40%, rgba(15,90,65,0.25), transparent 60%);
    background-attachment:fixed;
    color:white;
    transition:0.4s;
}

/* LIGHT MODE */

body.light{
    background:#eef6f2;
    background-image:none;
    color:#111827;
}

body.light nav,
body.light .hero-card,
body.light .project-card,
body.light .cert-card,
body.light .contact-box,
body.light .gallery-item,
body.light .info-box{
    background:white;
    color:black;
}

body.light .project-title p,
body.light .about-text,
body.light .contact-box p,
body.light .info-box{
    color:#374151;
}

/* NAVBAR */

nav{
    width:100%;
    background:#04180F;
    padding:15px 7%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    position:sticky;
    top:0;
    z-index:1000;
}

.nav-left{
    display:flex;
    align-items:center;
    gap:15px;
}

.nav-left img{
    width:60px;
    height:60px;
    border-radius:15px;
    object-fit:cover;
}

.nav-text h2{
    font-size:24px;
}

.nav-text p{
    color:#9DB8AD;
    font-size:14px;
}

.nav-right{
    display:flex;
    gap:15px;
    align-items:center;
}

.toggle-btn{
    background:#0C2E23;
    border:none;
    color:white;
    font-size:20px;
    width:45px;
    height:45px;
    border-radius:50%;
    cursor:pointer;
}

.menu{
    font-size:35px;
}

/* HERO */

.hero{
    padding:40px 7%;
}

.hero-card{
    background:
        linear-gradient(160deg, rgba(3,18,13,0.55) 0%, rgba(3,18,13,0.85) 70%),
        linear-gradient(115deg, #04170F 0%, #0B4A35 22%, #03140E 38%, #127A55 52%, #052A1D 66%, #0E5E43 82%, #03120D 100%);
    border:1px solid rgba(63,214,154,0.25);
    box-shadow:0 25px 60px rgba(0,0,0,0.45);
    border-radius:30px;
    padding:40px;
}

.hero-card h1{
    font-size:55px;
    margin-bottom:15px;
}

.hero-card h1 span{
    color:#3FD69A;
}

.hero-card h3{
    color:#3FD69A;
    margin-bottom:35px;
    line-height:1.7;
    font-size:28px;
}

.info-box{
    background:#0C2E23;
    padding:18px 25px;
    border-radius:18px;
    margin-bottom:18px;
    color:#D3E3DC;
    font-size:18px;
}

.info-box a{
    color:#3FD69A;
    text-decoration:none;
}

.about-text{
    margin-top:35px;
    line-height:2;
    color:#D3E3DC;
    font-size:18px;
}

/* SECTION */

section{
    padding:90px 7%;
}

.section-title{
    text-align:center;
    font-size:45px;
    color:#3FD69A;
    margin-bottom:60px;
}

/* SKILLS */

.skills{
