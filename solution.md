
## **Instructor solution**
```
const express = require('express')
const app = express()

app.set('view engine', 'ejs')

app.get('/', (req, res) => {
  res.render('home.ejs')
})

app.get('/treasure', (req, res) => {
  res.render('treasure.ejs')
})

app.get('/dungeon', (req, res) => {
  res.render('dungeon.ejs')
})

// All other existing routes remain unchanged.

app.listen(3000, () => {
  console.log('The Kingdom of Express is open!')
})
```

The solution to Level Up Challenge 2 would look like this:

```
app.get('/visit/:location', (req, res) => {
  const location = req.params.location

  if (location === 'forest') {
    res.render('forest.ejs')
  } else if (location === 'mountain') {
    res.render('mountain.ejs')
  } else if (location === 'desert') {
    res.render('desert.ejs')
  } else {
    res.render('not-found.ejs')
  }
})
```

And Level Up Challenge 3:

```
app.get('/quest', (req, res) => {
  const difficulty = req.query.difficulty

  if (difficulty === 'easy') {
    res.render('easy.ejs')
  } else if (difficulty === 'medium') {
    res.render('medium.ejs')
  } else if (difficulty === 'hard') {
    res.render('hard.ejs')
  } else {
    res.render('quest.ejs')
  }
})
```

