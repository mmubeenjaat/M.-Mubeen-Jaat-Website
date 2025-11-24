# M. Mubeen Jaat Website
<!DOCTYPE html>
<html lang="en">
<head>
<style>
    .banner {
      width: 100%;
      background: #ffcc33;
      overflow: hidden;
      white-space: nowrap;
      box-shadow: 0 2px 8px rgba(0,0,0,0.2);
      font-family: Arial, sans-serif;
      font-weight: bold;
      font-size: 24px;
      color: #222;
      padding: 12px 0;
      position: relative;
margin-bottom: 50px;
    }
    .banner span {
      display: inline-block;
      padding-left: 100%;
      animation: scroll-left 40s linear infinite;
    }
    @keyframes scroll-left {
      0% {
        transform: translateX(0%);
      }
      100% {
        transform: translateX(-100%);
      }
    }
  </style>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>M. Mubeen Jaat - Author Page</title>
  <style>
    body {

      font-family: Arial, sans-serif;
      background-color: #f0f0f0;
      margin: 0;
      padding: 20px;
      text-align: center;
    }
    h1 {
      margin-bottom: 30px;
      color: #333;
    }
    .gallery {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px;
    }
    .gallery img {
      width: 300px;
      height: 440px;
      object-fit: cover;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.2);
      transition: transform 0.3s ease;
      cursor: pointer;
    }
    .gallery img:hover {
      transform: scale(1.05);

    }
  </style>
</head>
<body>
  <div class="banner">
    <span> •  Welcome To The M. Mubeen Jaat - Author Page &nbsp;&nbsp;&nbsp; • &nbsp;&nbsp;&nbsp; Welcome To The M. Mubeen Jaat - Author Page &nbsp;&nbsp;&nbsp; • &nbsp;&nbsp;&nbsp;Welcome To The M. Mubeen Jaat - Author Page &nbsp;&nbsp;&nbsp; • &nbsp;&nbsp;&nbsp; Welcome To The M. Mubeen Jaat - Author Page &nbsp;&nbsp;&nbsp; • &nbsp;&nbsp;&nbsp</span>
  </div>
</body>
<!-- ================== FIXED MY DEBUT BOOK SECTION ================== -->
<style>
.book-section {
  max-width: 900px;
  margin: 40px auto 60px auto;
  padding: 25px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 3px 10px rgba(0,0,0,0.15);
  font-family: Times New Roman, sans-serif;
  text-align: left;
}

.book-header {
  font-size: 46px;
  font-weight: 900;
  text-align: center;
  margin-bottom: 15px;
  color: #222;
}

.book-container {
  display: flex;
  justify-content: center;
  gap: 25px;
  flex-wrap: wrap;
  align-items: center;
}

/* cover wrapper: relative so front & back stack */
.book-cover-wrap {
  width: 360px;
  height: 540px; /* fixed height so stacking aligns */
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0,0,0,0.25);
  cursor: pointer;
}

/* both images cover the same area */
.book-cover-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  position: absolute;
  top: 0;
  left: 0;
  transition: opacity 0.35s ease, transform 0.35s ease;
  display: block;
}

/* front visible by default */
.book-cover-front {
  z-index: 2;
  opacity: 1;
  transform: scale(1);
}

/* back hidden by default */
.book-cover-back {
  z-index: 1;
  opacity: 0;
  transform: scale(1.02);
}

/* on hover swap visibility */
.book-cover-wrap:hover .book-cover-front {
  opacity: 0;
  transform: scale(0.98);
}
.book-cover-wrap:hover .book-cover-back {
  opacity: 1;
  transform: scale(1);
}

.book-description {
  flex: 1;
  font-size: 16px;
  line-height: 1.6;
  color: #333;
  margin-top: 10px;
}
</style>

<div class="book-section">
  <h1 class="book-header"> My Debut Book</h1>

  <div class="book-container">

    <!-- Book Cover (Front visible; Back appears on hover) -->
    <div class="book-cover-wrap" aria-label="Book cover. Hover to view back cover.">
      <img src="https://i.postimg.cc/QdHDQ4Sb/New-Front-Cover.jpg"
           alt="Front cover - Journey of Life" class="book-cover-front" />
      <img src="https://i.postimg.cc/HkRgBwPK/My-book-Back-Cover.png"
           alt="Back cover - Journey of Life" class="book-cover-back" />
    </div>

    <!-- Description -->
    <div class="book-description">

      <h2>Journey of Life: Karachi to Islamabad</h2>

      <p>
      "Journey of Life: Karachi to Islamabad" is not just a story it's an emotional journey of struggle, love, heartbreak, and transformation. 
      Written by M. Mubeen Jaat, this memoir reveals how life changes when destiny pushes us beyond our limits.
      </p>

      <p>
      From Karachi's chaos to Islamabad's silence, this true story follows a young man searching for meaning, peace, and healing. 
      It explores heartbreak, betrayal, loneliness and the powerful rebirth that follows.
      </p>

      <p>
      This book is a reminder that every setback is a setup for a greater comeback.
      Through faith and resilience, the author proves that broken hearts can rise again.
      </p>

      <p>
      A soul-touching memoir for anyone who has faced pain, loss, or emotional struggle and still chooses hope.
      </p>

      <ul>
        <li>Real-life journey of courage & emotional growth</li>
        <li>Heartfelt storytelling filled with raw honesty</li>
        <li>Powerful lessons on faith, betrayal & transformation</li>
        <li>Authentic Pakistani experiences with universal lessons</li>
      </ul>

    </div>

  </div>
</div>
<!-- ================== END FIXED BOOK SECTION ================== -->
<div class="buy-now-box">
  <a href="https://www.barnesandnoble.com/w/journey-of-life-m-mubeen-jaat/1147233875" 
     class="buy-btn" target="_blank">
   Punch The Button & Buy Now The Book
  </a>
</div>

<style>
.buy-now-box {
  text-align: center;
  margin-top: 30px;
  margin-bottom: 40px;
}

.buy-btn {
  background-color: #333;
  color: white;
  padding: 15px 35px;
  border-radius: 10px;
  font-size: 20px;
  font-weight: bold;
  text-decoration: none;
  display: inline-block;
  transition: 0.3s ease;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}

.buy-btn:hover {
  background-color: #FFD700; /* Gold hover */
  color: #222;
}
</style>



<h1 style="margin-top:20px; margin-bottom:25px; color:#333;">Joyful Moments</h1>

<body>
  
  <div class="gallery">
    <img src="https://i.postimg.cc/d1Fjp2g5/M-Mubeen-Jaat-(1).jpg" alt="Image 1" />
    <img src="https://i.postimg.cc/PxHQ9W0V/M-Mubeen-Jaat-(10).jpg" alt="Image 2" />
    <img src="https://i.postimg.cc/Jn85vNST/M-Mubeen-Jaat-(11).jpg" alt="Image 3" />
    <img src="https://i.postimg.cc/Hxm9RwFB/M-Mubeen-Jaat-(12).jpg" alt="Image 4" />
    <img src="https://i.postimg.cc/G2RxVF6W/M-Mubeen-Jaat-(13).jpg" alt="Image 5" />
    <img src="https://i.postimg.cc/TwxJFVBg/M-Mubeen-Jaat-(14).jpg" alt="Image 6" />
    <img src="https://i.postimg.cc/63hfX7X9/M-Mubeen-Jaat-(2).jpg" alt="Image 7" />
    <img src="https://i.postimg.cc/hj01BJBn/M-Mubeen-Jaat-(3).jpg" alt="Image 8" />
    <img src="https://i.postimg.cc/hj01BJBB/M-Mubeen-Jaat-(4).jpg" alt="Image 9" />
    <img src="https://i.postimg.cc/wvkQptpd/M-Mubeen-Jaat-(5).jpg" alt="Image 10" />
    <img src="https://i.postimg.cc/1tSr2GLQ/M-Mubeen-Jaat-(6).jpg" alt="Image 11" />
    <img src="https://i.postimg.cc/C14sgZVr/M-Mubeen-Jaat-(7).jpg" alt="Image 12" />
    <img src="https://i.postimg.cc/1tSr2GbL/M-Mubeen-Jaat-(8).jpg" alt="Image 13" />
    <img src="https://i.postimg.cc/RFTLB3Br/M-Mubeen-Jaat-(9).jpg" alt="Image 14" />
 <style>
  footer {
    background-color: #222;
    color: white;
    padding: 30px 20px;
    text-align: center;
    font-family: Times New Roman, sans-serif;
    margin-top: 50px;
    border-radius: 10px;
  }

  footer h2 {
    margin: 10px 0 8px 0;
    font-weight: 600;
  }

  .footer-buttons {
    margin: 15px 0 25px 0;
  }

  .btn-footer {
    background-color: #333;
    color: white;
    padding: 12px 25px;
    margin: 8px;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    font-size: 16px;
    cursor: pointer;
    text-decoration: none;
    display: inline-block;
    transition: background-color 0.3s ease, color 0.3s ease;
  }

  .btn-footer:hover {
    background-color: #FFD700; /* gold */
    color: #222; /* dark background */
  }
</style>
<div class="footer-box about-box">
<style>
.about-box {
  font-family: "Times New Roman", serif !important;
}
</style>

    <h2>About the Author</h2>
    <p>
      M. Mubeen Jaat was born on March 7, 2006, in Multan, Pakistan. When he was just two years old, his family moved to Karachi, where he has lived ever since.
     </p>
     <p>
 Growing up in the city of lights, Mubeen witnessed both the struggles and the silent strengths of everyday life - lessons that shaped his perspective and passion for storytelling.
</p>
     <p>

      Through his writing, Mubeen expresses raw emotions, personal growth, and the reality of human struggle.
</p>
     <p>

 His words carry the voice of a generation that fights quietly yet hopes endlessly.
</p>
     <p>
      Journey of Life: Karachi to Islamabad is his first deeply personal and inspiring memoir, sharing how faith, resilience, and courage can turn pain into purpose. 
</p>
     <p>
His mission is to touch hearts and remind readers that no matter how dark the road gets - hope always finds a way.
    </p>
  </div>

<footer>
  <h2>Visit my website:</h2>
  <div class="footer-buttons">
    <a href="https://sites.google.com/view/m-mubeen-jaat-author/home" target="_blank" class="btn-footer">M. Mubeen Jaat Website</a>
  </div>

  <h2>Follow me on social media:</h2>
  <div class="footer-buttons">
    <a href="https://www.instagram.com/m.mubeenjaat" target="_blank" class="btn-footer">Instagram</a>
    <a href="https://pk.linkedin.com/in/m-mubeen-jaat-84534a281" target="_blank" class="btn-footer">LinkedIn</a>
    <a href="https://www.facebook.com/share/14N8HLwoLGE/" target="_blank" class="btn-footer">Facebook</a>
    <a href="https://www.goodreads.com/author/show/61392092.M_Mubeen_Jaat" target="_blank" class="btn-footer">Goodreads</a>
  </div>
<p>© 2025 M. Mubeen Jaat. All rights reserved.</p>
</footer>

