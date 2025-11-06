
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MMCXI | Effortless Elegance</title>
  <link rel="stylesheet" href="style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=Quicksand:wght@400;600&display=swap" rel="stylesheet">
</head>
<body>
  <!-- Hero Section -->
  <header class="hero">
    <div class="overlay"></div>
    <div class="hero-content">
      <h1>MMCXI</h1>
      <p>Effortless Elegance · Modern Femininity</p>
      <a href="#shop" class="btn">Shop Now</a>
    </div>
  </header>

  <!-- Shop Section -->
  <section id="shop" class="section shop">
    <h2>Shop the Collection</h2>
    <div class="grid products">
      <div class="product"><img src="https://source.unsplash.com/400x500/?fashion,dress" alt=""><p>Dresses</p></div>
      <div class="product"><img src="https://source.unsplash.com/400x500/?fashion,top" alt=""><p>Tops</p></div>
      <div class="product"><img src="https://source.unsplash.com/400x500/?fashion,skirt" alt=""><p>Bottoms</p></div>
      <div class="product"><img src="https://source.unsplash.com/400x500/?fashion,ethnic" alt=""><p>Ethnic Wear</p></div>
      <div class="product"><img src="https://source.unsplash.com/400x500/?fashion,accessories" alt=""><p>Accessories</p></div>
    </div>
  </section>

  <!-- Shop the Look -->
  <section id="look" class="section look">
    <h2>Shop the Look</h2>
    <div class="grid looks">
      <div class="look-card"><img src="https://source.unsplash.com/500x600/?outfit,style" alt=""><p>Casual Chic</p></div>
      <div class="look-card"><img src="https://source.unsplash.com/500x600/?streetstyle,fashion" alt=""><p>Street Elegance</p></div>
      <div class="look-card"><img src="https://source.unsplash.com/500x600/?evening,gown" alt=""><p>Evening Glamour</p></div>
    </div>
  </section>

  <!-- AI Style Quiz -->
  <section id="quiz" class="section quiz">
    <h2>AI Style Quiz</h2>
    <form id="styleQuiz">
      <label>1. What's your go-to vibe?</label>
      <select name="vibe">
        <option value="romantic">Romantic</option>
        <option value="minimal">Minimalist</option>
        <option value="boho">Boho</option>
      </select>

      <label>2. Favorite color palette?</label>
      <select name="palette">
        <option value="neutrals">Neutrals</option>
        <option value="pastels">Pastels</option>
        <option value="bold">Bold</option>
      </select>

      <label>3. What’s your ideal outfit for a weekend?</label>
      <select name="weekend">
        <option value="dress">A flowy dress</option>
        <option value="denim">Denim & tee</option>
        <option value="ethnic">Ethnic elegance</option>
      </select>

      <button type="submit" class="btn">Reveal My Style</button>
    </form>
    <div id="quizResult" class="quiz-result"></div>
  </section>

  <!-- Upload Your Photo -->
  <section id="upload" class="section upload">
    <h2>Upload Your Photo</h2>
    <input type="file" id="photoInput" accept="image/*" />
    <div class="photo-preview" id="photoPreview">Your photo will appear here 💖</div>
  </section>

  <!-- Lookbook Gallery -->
  <section id="lookbook" class="section lookbook">
    <h2>Lookbook & Inspiration</h2>
    <div class="masonry">
      <img src="https://source.unsplash.com/300x400/?fashion,portrait" alt="">
      <img src="https://source.unsplash.com/300x400/?style,model" alt="">
      <img src="https://source.unsplash.com/300x400/?runway,outfit" alt="">
      <img src="https://source.unsplash.com/300x400/?women,fashion" alt="">
      <img src="https://source.unsplash.com/300x400/?designer,lookbook" alt="">
      <img src="https://source.unsplash.com/300x400/?fashion,pose" alt="">
    </div>
  </section>

  <!-- Blog Section -->
  <section id="blog" class="section blog">
    <h2>Blog & Style Tips</h2>
    <div class="grid posts">
      <article><img src="https://source.unsplash.com/400x300/?fashion,blog" alt=""><h3>5 Effortless Looks for Brunch</h3><p>Discover pastel-inspired outfits that balance comfort and chic.</p></article>
      <article><img src="https://source.unsplash.com/400x300/?makeup,beauty" alt=""><h3>Beauty Meets Simplicity</h3><p>Minimal makeup and glowing skin — the perfect combo.</p></article>
      <article><img src="https://source.unsplash.com/400x300/?style,trends" alt=""><h3>Trends to Watch</h3><p>From blush tones to soft tailoring — what’s hot this season.</p></article>
    </div>
  </section>

  <!-- Footer -->
  <footer class="footer">
    <h2>MMCXI</h2>
    <p>Elegance redefined for Gen Z girls & modern women.</p>
    <form class="newsletter">
      <input type="email" placeholder="Enter your email" required>
      <button type="submit" class="btn">Subscribe</button>
    </form>
    <div class="socials">
      <a href="#">Instagram</a> · <a href="#">Pinterest</a> · <a href="#">TikTok</a>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>
