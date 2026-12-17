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
