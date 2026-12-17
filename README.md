<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Discover Amsterdam</title>
    <link rel="stylesheet" href="prelimlab3style.css" />
  </head>
  <body>
    <!-- HEADER SECTION -->
    <header>
      <h1>Discover Amsterdam</h1>
      <p>Explore the Beauty, Culture, and History of the Netherlands</p>

      <!-- NAVIGATION MENU -->
      <nav>
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#gallery">Gallery</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <!-- HOME SECTION -->

      <section id="#home">
        <h2>Welcome to Amsterdam!</h2>

        <p>
          Welcome to Amsterdam, one of the most beautiful and charming cities in
          Europe. Discover its famous canals, historic buildings, colorful
          streets, and unique culture. Whether you love history, art,
          architecture, or traveling, Amsterdam has something special to offer.
        </p>

        <figure>
          <img
            src="https://images.unsplash.com/photo-1512470876302-972faa2aa9a4?w=900"
            alt="Beautiful view of Amsterdam canals and buildings"
            width="600"
            height="350"
          />
          <figcaption>
            A beautiful view of Amsterdam's famous canals.
          </figcaption>
        </figure>

        <p>
          Start your journey and discover what makes Amsterdam a wonderful
          destination!
        </p>
      </section>

      <hr />

      <!-- ABOUT SECTION -->
      <section id="about">
        <h2>About Amsterdam</h2>

        <article>
          <h3>Location</h3>

          <p>
            Amsterdam is the capital city of the Netherlands, located in the
            western part of the country. It is famous for its beautiful canals,
            bridges, bicycles, and historic architecture. The city is also an
            important center for tourism, business, education, and culture.
          </p>
        </article>

        <article>
          <h3>History</h3>

          <p>
            Amsterdam began as a small fishing village during the 12th century.
            It developed into an important trading center during the Dutch
            Golden Age in the 17th century. Its canals, merchant houses, and
            historic buildings reflect its rich history. Today, Amsterdam is
            recognized as one of Europe's most visited cities.
          </p>
        </article>

        <article>
          <h3>Why I Like Amsterdam</h3>

          <p>
            Amsterdam is one of my dream destinations because of its peaceful
            atmosphere, beautiful scenery, and fascinating architecture. I
            especially admire the houses beside the canals and the many bicycles
            throughout the city.
          </p>

          <p>
            I also appreciate its museums, art, and cultural diversity. I would
            love to walk along its streets, explore its historical places, and
            experience the unique lifestyle of its people someday.
          </p>
        </article>
      </section>

      <hr />

      <!-- GALLERY SECTION -->
      <section id="gallery">
        <h2>Amsterdam Photo Gallery</h2>

        <p>
          Take a look at some beautiful sights and famous attractions in
          Amsterdam.
        </p>

        <figure>
          <img
            src="https://images.unsplash.com/photo-1512470876302-972faa2aa9a4?w=500"
            alt="Amsterdam canal houses"
            width="300"
            height="200"
          />
          <figcaption>1. Brouwersgracht</figcaption>
        </figure>

        <figure>
          <img
            src="c:\Users\Trina\Downloads\download (1).jfif"
            alt="Amsterdam canal view"
            width="300"
            height="200"
          />
          <figcaption>2. Beautiful Amsterdam Canals</figcaption>
        </figure>

        <figure>
          <img
            src="https://images.unsplash.com/photo-1513622470522-26c3c8a854bc?w=500"
            alt="Amsterdam city architecture"
            width="300"
            height="200"
          />
          <figcaption>3. Historic City Architecture</figcaption>
        </figure>

        <figure>
          <img
            src="https://images.unsplash.com/photo-1554048612-b6a482bc67e5?w=500"
            alt="European city street"
            width="300"
            height="200"
          />
          <figcaption>4. Charming European Streets</figcaption>
        </figure>

        <figure>
          <img
            src="https://images.unsplash.com/photo-1491553895911-0055eca6402d?w=500"
            alt="Bicycle in a European city"
            width="300"
            height="200"
          />
          <figcaption>5. Bicycle Culture</figcaption>
        </figure>

        <figure>
          <img
            src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=500"
            alt="Beautiful European landscape"
            width="300"
            height="200"
          />
          <figcaption>6. Beautiful European Scenery</figcaption>
        </figure>
      </section>

      <hr />

      <!-- CONTACT SECTION -->
      <section id="contact">
        <h2>Contact Us</h2>

        <p>
          Do you have questions or want to learn more about Amsterdam? Send us a
          message!
        </p>

        <form action="#" method="post">
          <p>
            <label for="name">Full Name:</label><br />
            <input
              type="text"
              id="name"
              name="name"
              placeholder="Enter your name"
              required
            />
          </p>

          <p>
            <label for="email">Email Address:</label><br />
            <input
              type="email"
              id="email"
              name="email"
              placeholder="Enter your email"
              required
            />
          </p>

          <p>
            <label for="message">Your Message:</label><br />
            <textarea
              id="message"
              name="message"
              rows="5"
              cols="40"
              placeholder="Write your message here..."
              required
            ></textarea>
          </p>

          <button type="submit">Submit</button>
          <button type="reset">Reset</button>
        </form>
      </section>
    </main>

    <hr />

    <!-- FOOTER SECTION -->
    <footer>
      <p><strong>Student Name:</strong> Kristoffe Mikee Y. Lagman</p>

      <p>
        <strong>Program & Year and Section:</strong> BS Computer Science - 1CS-C
      </p>

      <p>&copy; 2026 Discover Amsterdam. All Rights Reserved.</p>
    </footer>
  </body>
</html>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial;
  scroll-behavior: smooth;
}

body {
  background-color: #f4f7fb;
  color: #1e293b;
  padding-top: 0px;
  line-height: 1.7;
}

/* HEADER SECTION */
header {
  background-color: #142d4e;
  color: white;
  padding: 20px 8%;
  text-align: center;
  align-items: baseline;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}

header h1 {
  color: white;
  margin-bottom: 5px;
}

header p {
  color: #dceaf7;
}

/* NAVIGATION MENU */
nav {
  background-color: #24527a;
  margin-top: 5px;
  margin-bottom: 0px;
  width: 100%;
  text-align: center;
}

nav ul {
  display: flex;
  justify-content: center;
  list-style: none;
  gap: 25px;
}

nav ul li a {
  display: block;
  color: white;
  text-decoration: none;
  font-weight: bold;
  padding: 10px;
}

nav ul li a:hover {
  color: #8ecae6;
}

/* MAIN CONTENT */
main {
  width: 100%;
  margin: auto;
}

#home {
  scroll-margin-top: 140px;
}
/* ALL SECTIONS */
section {
  padding: 70px 10%;
  scroll-margin-top: 140px;
}

section h2 {
  font-size: 32px;
  color: #142d4e;
  text-align: center;
  margin-bottom: 25px;
}

section p {
  line-height: 1.8;
  margin-bottom: 15px;
}

/* HOME SECTION */
main > section:first-child {
  min-height: 80vh;
  background-color: #dceaf7;
  text-align: center;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

main > section:first-child p {
  max-width: 750px;
  text-align: center;
}

main > section:first-child figure img {
  width: 100%;
  max-width: 750px;
  height: 350px;
  object-fit: cover;
  border-radius: 12px;
  border: 5px solid white;
}

figcaption {
  color: #426b91;
  font-style: italic;
  margin-top: 10px;
}

/* ABOUT SECTION */
#about {
  background-color: #f4f7fb;
}

#about article {
  background-color: white;
  padding: 25px;
  margin-bottom: 20px;
  border-radius: 12px;
  border: 1px solid #d5e1ed;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
}

#about article h3 {
  color: #24527a;
  margin-bottom: 12px;
}

/* GALLERY SECTION */
#gallery {
  background-color: #dceaf7;
  text-align: center;
}

#gallery figure {
  display: inline-block;
  vertical-align: top;
  width: 30%;
  margin: 12px 1%;
  padding: 12px;
  background-color: white;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
}

#gallery figure img {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 8px;
  transition: transform 0.3s ease;
}

#gallery figure img:hover {
  transform: scale(1.05);
}

#gallery figcaption {
  color: #142d4e;
  font-weight: bold;
  font-style: normal;
}

/* CONTACT SECTION */
#contact {
  background-color: #f4f7fb;
  text-align: center;
}

#contact form {
  background-color: white;
  max-width: 600px;
  margin: 25px auto;
  padding: 30px;
  border-radius: 12px;
  border: 1px solid #d5e1ed;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
  text-align: left;
}

#contact label {
  color: #24527a;
  font-weight: bold;
}

input,
textarea {
  width: 100%;
  padding: 12px;
  margin-top: 8px;
  border: 1px solid #d5e1ed;
  border-radius: 6px;
  font-size: 15px;
}

input:focus,
textarea:focus {
  outline: none;
  border: 2px solid #426b91;
}

textarea {
  resize: vertical;
}

/* BUTTONS */
button {
  background-color: #142d4e;
  color: white;
  border: none;
  padding: 12px 25px;
  margin: 10px 5px 0 0;
  border-radius: 25px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background-color: #426b91;
}

/* FOOTER SECTION */
footer {
  background-color: #142d4e;
  color: white;
  text-align: center;
  padding: 25px;
}

footer p {
  margin: 5px 0;
}

/* HORIZONTAL LINE */
hr {
  border: none;
  border-top: 1px solid #d5e1ed;
}

/* RESPONSIVE DESIGN */
@media screen and (max-width: 768px) {
  body {
    padding-top: 150px;
  }

  header {
    padding: 15px 5%;
  }

  header h1 {
    font-size: 25px;
  }

  nav ul {
    flex-wrap: wrap;
    gap: 5px;
  }

  nav ul li a {
    padding: 8px;
    font-size: 14px;
  }

  section {
    padding: 45px 5%;
  }

  main > section:first-child figure img {
    height: 250px;
  }

  #gallery figure {
    width: 90%;
    margin: 12px auto;
  }

  #contact form {
    padding: 20px;
  }
}
