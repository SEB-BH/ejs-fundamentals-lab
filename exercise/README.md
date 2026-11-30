<h1>
  <span class="headline">EJS Fundamentals Lab</span>
  <span class="subhead">Exercise</span>
</h1>

## **PART 1: Update your routes**

Create the following files inside your `views` directory:

```
views/
├── home.ejs
├── treasure.ejs
└── dungeon.ejs
```

For each of the following routes:

- `/`
- `/treasure`
- `/dungeon`

Complete the following steps:

1. Add the HTML boilerplate to your EJS file.
2. Move the HTML from the route handler into the corresponding EJS file.
3. Replace `res.send()` with `res.render()`.
4. Test the route in your browser.

Your website should look and behave exactly as it did before!

> 💡 You do not need to make any changes to your other routes.

## **PART 2**

### Expand the Kingdom

Create three new locations for visitors to explore:

- 🌲 The Enchanted Forest
- 🏔️ The Frozen Mountain
- 🏜️ The Hidden Desert

Each location should have its own EJS file, a heading, a short description and a link back to the home page.

Update your home page to include links to these new locations.

### Choose your destination

Instead of creating a separate route handler for every new location, can you use a single route with a URL parameter?

```
app.get('/visit/:location', (req, res) => {
  const location = req.params.location

  // Your code here
})
```

Use conditional logic to decide which EJS file to render.

| URL                    | EJS file to render |
| ---------------------- | ------------------ |
| `/visit/forest`        | `forest.ejs`       |
| `/visit/mountain`      | `mountain.ejs`     |
| `/visit/desert`        | `desert.ejs`       |

### Choose your difficulty

Create a new route called `/quest` that accepts a query parameter called `difficulty`.

Depending on the difficulty selected, render a different EJS file.

| URL                        | EJS file to render |
| -------------------------- | ------------------ |
| `/quest?difficulty=easy`   | `easy.ejs`         |
| `/quest?difficulty=medium` | `medium.ejs`       |
| `/quest?difficulty=hard`   | `hard.ejs`         |
| `/quest`                   | `quest.ejs`        |

The `quest.ejs` page should contain links that allow visitors to choose their difficulty.

Be creative! Give each quest a different story or challenge.

### **Challenge: Style the Kingdom**

Use your HTML and CSS skills to improve the appearance of your website. You could add images, background colors, fonts and more interesting layouts.

Remember that you can put regular css between `<style>` tags in the head of your html pages.

### **Challenge: Create a 404 page**

Research *splat routes to create a custom 404 page.  Create and render a `not-found.ejs` file for locations that do not exist.