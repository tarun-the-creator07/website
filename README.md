# Ex.05 Restaurant Website
# Date:16/11/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
# ADMINSTRATION:
``` 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Crown Kitchen | Administration</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <div class="page-container">
    <header class="site-header">
      <a href="index.html" class="brand-lockup">
        <img src="images/logo.svg" alt="Spice Crown Kitchen Logo" class="brand-logo">
        <span class="brand-title">Spice Crown Kitchen</span>
      </a>

      <nav class="main-nav" aria-label="Primary Navigation">
        <ul class="nav-list">
          <li><a href="index.html" class="nav-link">Home</a></li>
          <li><a href="menu.html" class="nav-link">Menu</a></li>
          <li><a href="administration.html" class="nav-link active">Administration</a></li>
          <li><a href="contact.html" class="nav-link">Contact Us</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <section class="page-intro">
        <h1>Administration &amp; Culinary Team</h1>
        <p>
          Meet the six passionate professionals leading Spice Crown Kitchen's spice craftsmanship,
          tandoor artistry, and warm guest hospitality.
        </p>
      </section>

      <section class="team-grid" aria-label="Administration Team">
        <article class="team-card">
          <img src="images/staff-1.jpg" alt="Nandini Rao - Founder and Director" class="team-photo">
          <div class="team-info">
            <h2 class="team-name">Nandini Rao</h2>
            <span class="team-role">Founder &amp; Director</span>
            <p class="team-bio">
              Restaurateur with two decades of fine-dining stewardship, championing regional
              spice blends and authentic heritage recipes.
            </p>
          </div>
        </article>

        <article class="team-card">
          <img src="images/staff-2.jpg" alt="Chef Arjun Malhotra - Executive Chef" class="team-photo">
          <div class="team-info">
            <h2 class="team-name">Chef Arjun Malhotra</h2>
            <span class="team-role">Executive Head Chef</span>
            <p class="team-bio">
              Specialist in Mughlai curries and slow-cooked dum biryanis, overseeing daily
              spice roasting and seasonal menu creation.
            </p>
          </div>
        </article>

        <article class="team-card">
          <img src="images/staff-3.jpg" alt="Chef Rohan Kulkarni - Tandoor Chef" class="team-photo">
          <div class="team-info">
            <h2 class="team-name">Chef Rohan Kulkarni</h2>
            <span class="team-role">Master Tandoor Chef</span>
            <p class="team-bio">
              Leads our charcoal clay-oven station, perfecting smoky marinades, handmade
              naan breads, and crisp tandoori skewers.
            </p>
          </div>
        </article>

        <article class="team-card">
          <img src="images/staff-4.jpg" alt="Ananya Deshmukh - Operations Manager" class="team-photo">
          <div class="team-info">
            <h2 class="team-name">Ananya Deshmukh</h2>
            <span class="team-role">Operations Manager</span>
            <p class="team-bio">
              Manages dining room hospitality, staff training, and seamless execution for
              family celebrations and corporate banquets.
            </p>
          </div>
        </article>

        <article class="team-card">
          <img src="images/staff-5.jpg" alt="Siddharth Menon - Spice and Beverage Curator" class="team-photo">
          <div class="team-info">
            <h2 class="team-name">Siddharth Menon</h2>
            <span class="team-role">Beverage &amp; Chai Curator</span>
            <p class="team-bio">
              Crafts artisanal mango lassis, masala chai infusions, and spiced botanical
              refreshers paired to balance bold curries.
            </p>
          </div>
        </article>

        <article class="team-card">
          <img src="images/staff-6.jpg" alt="Karan Subramanian - Guest Experience Lead" class="team-photo">
          <div class="team-info">
            <h2 class="team-name">Karan Subramanian</h2>
            <span class="team-role">Guest Experience Lead</span>
            <p class="team-bio">
              Coordinates table reservations, festival feast bookings, and dietary preferences
              with attentive personal care.
            </p>
          </div>
        </article>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-top">
        <div class="footer-emblem-box">
          <img src="images/logo.svg" alt="Spice Crown Kitchen Emblem">
        </div>
        <div class="footer-divider-area">
          <hr class="footer-rule">
        </div>
      </div>
      <p class="footer-credit">
        Designed and Developed by <span class="footer-author">Tarun</span>
      </p>
    </footer>
  </div>
</body>
</html>


```
# CONTACT:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Crown Kitchen | Contact Us</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <div class="page-container">
    <header class="site-header">
      <a href="index.html" class="brand-lockup">
        <img src="images/logo.svg" alt="Spice Crown Kitchen Logo" class="brand-logo">
        <span class="brand-title">Spice Crown Kitchen</span>
      </a>

      <nav class="main-nav" aria-label="Primary Navigation">
        <ul class="nav-list">
          <li><a href="index.html" class="nav-link">Home</a></li>
          <li><a href="menu.html" class="nav-link">Menu</a></li>
          <li><a href="administration.html" class="nav-link">Administration</a></li>
          <li><a href="contact.html" class="nav-link active">Contact Us</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <section class="page-intro">
        <h1>Contact Us &amp; Reservations</h1>
        <p>
          Visit our courtyard dining hall, speak with our reservation desk, or book a table
          online for family dinners and weekend celebrations.
        </p>
      </section>

      <section class="contact-layout" aria-label="Contact Details and Booking Form">
        <div class="contact-panel">
          <h2>Reach Spice Crown Kitchen</h2>

          <div class="contact-item">
            <span class="contact-label">Restaurant Address</span>
            <p class="contact-value">
              214 Heritage Courtyard Avenue,<br>
              Banjara Enclave, Anna Nagar,<br>
              Chennai, Tamil Nadu - 600040
            </p>
          </div>

          <div class="contact-item">
            <span class="contact-label">Phone Numbers</span>
            <p class="contact-value">
              Table Reservations: <a href="tel:+914426218940">+91 44 2621 8940</a><br>
              Catering &amp; Banquets: <a href="tel:+919790144380">+91 97901 44380</a>
            </p>
          </div>

          <div class="contact-item">
            <span class="contact-label">E-mail Address</span>
            <p class="contact-value">
              General Desk: <a href="mailto:hello@spicecrownkitchen.com">hello@spicecrownkitchen.com</a><br>
              Reservations: <a href="mailto:bookings@spicecrownkitchen.com">bookings@spicecrownkitchen.com</a>
            </p>
          </div>

          <div class="contact-item">
            <span class="contact-label">Opening Hours</span>
            <p class="contact-value">
              Monday - Friday: 11:00 AM - 10:00 PM<br>
              Saturday: 11:00 AM - 11:00 PM<br>
              Sunday: 12:00 PM - 10:00 PM
            </p>
          </div>
        </div>

        <div class="contact-panel" id="booking">
          <h2>Book a Table</h2>
          <form class="booking-form" action="#booking" method="get">
            <div class="form-row">
              <div class="form-group">
                <label for="guest-name">Full Name</label>
                <input type="text" id="guest-name" name="name" placeholder="Enter your full name" required>
              </div>
              <div class="form-group">
                <label for="guest-email">E-mail</label>
                <input type="email" id="guest-email" name="email" placeholder="you@example.com" required>
              </div>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label for="guest-phone">Phone Number</label>
                <input type="tel" id="guest-phone" name="phone" placeholder="+91 98765 43210" required>
              </div>
              <div class="form-group">
                <label for="party-size">Number of Guests</label>
                <select id="party-size" name="guests">
                  <option value="2">2 Guests</option>
                  <option value="4">4 Guests</option>
                  <option value="6">6 Guests</option>
                  <option value="8">8+ Guests</option>
                </select>
              </div>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label for="visit-date">Preferred Date</label>
                <input type="date" id="visit-date" name="date" required>
              </div>
              <div class="form-group">
                <label for="visit-time">Preferred Time</label>
                <input type="time" id="visit-time" name="time" required>
              </div>
            </div>

            <div class="form-group">
              <label for="special-notes">Special Requests</label>
              <textarea id="special-notes" name="notes" rows="3" placeholder="Courtyard seating, spice preference, or occasion notes"></textarea>
            </div>

            <button type="submit" class="btn-submit">Reserve Table</button>
          </form>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-top">
        <div class="footer-emblem-box">
          <img src="images/logo.svg" alt="Spice Crown Kitchen Emblem">
        </div>
        <div class="footer-divider-area">
          <hr class="footer-rule">
        </div>
      </div>
      <p class="footer-credit">
        Designed and Developed by <span class="footer-author">Tarun</span>
      </p>
    </footer>
  </div>
</body>
</html>


```
# INDEX:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Crown Kitchen | Home</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <div class="page-container">
    <header class="site-header">
      <a href="index.html" class="brand-lockup">
        <img src="images/logo.svg" alt="Spice Crown Kitchen Logo" class="brand-logo">
        <span class="brand-title">Spice Crown Kitchen</span>
      </a>

      <nav class="main-nav" aria-label="Primary Navigation">
        <ul class="nav-list">
          <li><a href="index.html" class="nav-link active">Home</a></li>
          <li><a href="menu.html" class="nav-link">Menu</a></li>
          <li><a href="administration.html" class="nav-link">Administration</a></li>
          <li><a href="contact.html" class="nav-link">Contact Us</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <section class="hero-banner" aria-label="Weekend Special Offer">
        <img src="images/banner.jpg" alt="Royal Indian thali feast with aromatic curries and breads" class="hero-banner-img">
        <div class="hero-overlay">
          <h1 class="hero-title">30% Off This Weekend</h1>
          <p class="hero-text">
            Experience royal Indian hospitality with our slow-simmered curries, clay-oven tandoori
            specialties, and saffron-infused biryanis. Dine with family and friends this weekend
            and enjoy freshly baked garlic naan, handcrafted chutneys, and heritage desserts.
          </p>
        </div>
      </section>

      <section class="features-grid" aria-label="Restaurant Highlights">
        <article class="feature-card">
          <h2 class="feature-heading">Our New Menu</h2>
          <img src="images/card-menu.jpg" alt="Charcoal-roasted tandoori chicken skewers" class="feature-img">
          <p class="feature-copy">
            Explore twelve authentic regional dishes prepared with freshly ground whole spices.
            From smoky paneer tikka and velvety butter chicken to crispy masala dosa and
            golden gulab jamun, every plate honors timeless culinary tradition.
          </p>
          <a href="menu.html" class="feature-link">See our new menu</a>
        </article>

        <article class="feature-card">
          <h2 class="feature-heading">Book a table</h2>
          <img src="images/card-table.jpg" alt="Traditional vegetarian thali platter" class="feature-img">
          <p class="feature-copy">
            Reserve an intimate courtyard booth or a festive banquet table for family
            celebrations and weekend feasts. Our dining team is ready to welcome you with
            warm saffron tea and personalized hospitality from the moment you arrive.
          </p>
          <a href="contact.html#booking" class="feature-link">Book your table now</a>
        </article>

        <article class="feature-card">
          <h2 class="feature-heading">Opening Hours</h2>
          <img src="images/card-chef.jpg" alt="Chef preparing spiced dishes in the kitchen" class="feature-img">
          <p class="feature-copy">
            Our clay tandoor and spice kitchen fire up daily to serve freshly prepared
            lunches, evening snacks, and royal dinner platters throughout the week.
          </p>
          <ul class="hours-list">
            <li>Mon - Fri: 11am - 10pm</li>
            <li>Sat: 11am - 11pm</li>
            <li>Sun: 12pm - 10pm</li>
          </ul>
        </article>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-top">
        <div class="footer-emblem-box">
          <img src="images/logo.svg" alt="Spice Crown Kitchen Emblem">
        </div>
        <div class="footer-divider-area">
          <hr class="footer-rule">
        </div>
      </div>
      <p class="footer-credit">
        Designed and Developed by <span class="footer-author">Tarun</span>
      </p>
    </footer>
  </div>
</body>
</html>


```
# MENU:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Spice Crown Kitchen | Menu</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <div class="page-container">
    <header class="site-header">
      <a href="index.html" class="brand-lockup">
        <img src="images/logo.svg" alt="Spice Crown Kitchen Logo" class="brand-logo">
        <span class="brand-title">Spice Crown Kitchen</span>
      </a>

      <nav class="main-nav" aria-label="Primary Navigation">
        <ul class="nav-list">
          <li><a href="index.html" class="nav-link">Home</a></li>
          <li><a href="menu.html" class="nav-link active">Menu</a></li>
          <li><a href="administration.html" class="nav-link">Administration</a></li>
          <li><a href="contact.html" class="nav-link">Contact Us</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <section class="page-intro">
        <h1>Our Heritage Menu</h1>
        <p>
          Twelve freshly crafted Indian classics prepared with stone-ground spices,
          charcoal tandoor roasting, and farm-fresh herbs.
        </p>
      </section>

      <section class="menu-grid" aria-label="Menu Items">
        <article class="menu-card">
          <img src="images/menu-1.jpg" alt="Old Delhi Butter Chicken" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Mains</span>
              <span class="menu-price">$18</span>
            </div>
            <h2 class="menu-title">Old Delhi Butter Chicken</h2>
            <p class="menu-desc">Char-grilled chicken tikka simmered in velvety spiced tomato butter and kasuri methi gravy.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-2.jpg" alt="Royal Shrimp Biryani" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Mains</span>
              <span class="menu-price">$19</span>
            </div>
            <h2 class="menu-title">Royal Shrimp Biryani</h2>
            <p class="menu-desc">Fragrant aged basmati rice layered with saffron, caramelized onions, mint, and coastal spiced shrimp.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-3.jpg" alt="Smoky Paneer Tikka" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Starters</span>
              <span class="menu-price">$14</span>
            </div>
            <h2 class="menu-title">Smoky Paneer Tikka</h2>
            <p class="menu-desc">Cottage cheese cubes marinated in hung curd and ajwain, blistered with peppers in our clay tandoor.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-4.jpg" alt="Royal Tandoori Chicken" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Starters</span>
              <span class="menu-price">$17</span>
            </div>
            <h2 class="menu-title">Royal Tandoori Chicken</h2>
            <p class="menu-desc">Bone-in chicken marinated overnight in Kashmiri chili, ginger, and yogurt, roasted over glowing charcoal.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-5.jpg" alt="Crispy Punjabi Samosa" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Starters</span>
              <span class="menu-price">$9</span>
            </div>
            <h2 class="menu-title">Crispy Punjabi Samosa</h2>
            <p class="menu-desc">Flaky golden pastry triangles stuffed with spiced potatoes and green peas, served with tamarind chutney.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-6.jpg" alt="Garlic Butter Naan" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Breads</span>
              <span class="menu-price">$5</span>
            </div>
            <h2 class="menu-title">Garlic Butter Naan</h2>
            <p class="menu-desc">Hand-stretched leavened flatbread baked crisp against the tandoor wall and brushed with roasted garlic butter.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-7.jpg" alt="Slow-Simmered Dal Makhani" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Mains</span>
              <span class="menu-price">$15</span>
            </div>
            <h2 class="menu-title">Slow-Simmered Dal Makhani</h2>
            <p class="menu-desc">Whole black urad lentils slow-cooked overnight with tomato puree, ginger, and a swirl of fresh cream.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-8.jpg" alt="Palak Paneer" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Mains</span>
              <span class="menu-price">$16</span>
            </div>
            <h2 class="menu-title">Garden Palak Paneer</h2>
            <p class="menu-desc">Soft homemade paneer cubes folded into vibrant tempered spinach puree infused with roasted cumin.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-9.jpg" alt="Kashmiri Rogan Josh" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Mains</span>
              <span class="menu-price">$21</span>
            </div>
            <h2 class="menu-title">Kashmiri Rogan Josh</h2>
            <p class="menu-desc">Braised tender lamb simmered in aromatic cardamom, fennel, and Kashmiri red chili sauce.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-10.jpg" alt="Classic Masala Dosa" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Starters</span>
              <span class="menu-price">$13</span>
            </div>
            <h2 class="menu-title">Classic Masala Dosa</h2>
            <p class="menu-desc">Crisp fermented rice crepe filled with turmeric-spiced potato masala, served with sambar and coconut chutney.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-11.jpg" alt="Warm Gulab Jamun" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Desserts</span>
              <span class="menu-price">$8</span>
            </div>
            <h2 class="menu-title">Warm Gulab Jamun</h2>
            <p class="menu-desc">Golden khoya dumplings steeped in rose-water and green cardamom sugar syrup, garnished with pistachios.</p>
          </div>
        </article>

        <article class="menu-card">
          <img src="images/menu-12.jpg" alt="Mango Saffron Lassi" class="menu-img">
          <div class="menu-body">
            <div class="menu-meta">
              <span class="menu-category">Beverages</span>
              <span class="menu-price">$7</span>
            </div>
            <h2 class="menu-title">Mango Saffron Lassi</h2>
            <p class="menu-desc">Chilled whipped yogurt smoothie blended with sweet Alphonso mango pulp and a pinch of cardamom.</p>
          </div>
        </article>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-top">
        <div class="footer-emblem-box">
          <img src="images/logo.svg" alt="Spice Crown Kitchen Emblem">
        </div>
        <div class="footer-divider-area">
          <hr class="footer-rule">
        </div>
      </div>
      <p class="footer-credit">
        Designed and Developed by <span class="footer-author">Tarun</span>
      </p>
    </footer>
  </div>
</body>
</html>


```
# OUTPUT:

![alt text](<Screenshot 2026-12-11 192513.png>)

![alt text](<Screenshot 2026-12-11 192613.png>)

![alt text](<Screenshot 2026-12-11 192628-1.png>)

![alt text](<Screenshot 2026-12-11 192645.png>)

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
