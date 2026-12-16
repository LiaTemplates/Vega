<!--
author:   André Dietrich

email:    LiaScript@web.de

version:  0.1.0

language: en

narrator: US English Male

comment:  Interactive Vega and Vega-Lite charts in LiaScript courses: write a
          chart as JSON and render it, either editable or directly.

script:   https://cdn.jsdelivr.net/npm/vega@6.4.2
          https://cdn.jsdelivr.net/npm/vega-lite@6.5.0
          https://cdn.jsdelivr.net/npm/vega-embed@7.5.0

attribute: [Vega](https://vega.github.io) and
           [Vega-Lite](https://vega.github.io/vega-lite) by the UW Interactive
           Data Lab are licensed under
           [BSD-3-Clause](https://opensource.org/licenses/BSD-3-Clause)

@onload
window.LiaVega = (function () {
  const charts = new Set()

  function isDark() {
    return document.documentElement.classList.contains('lia-variant-dark')
  }

  // [row, column] (0-based) of a JSON.parse error, for the editor marker
  function positionOf(src, message) {
    let m = message.match(/line (\d+) column (\d+)/)
    if (m) return [parseInt(m[1]) - 1, parseInt(m[2]) - 1]
    m = message.match(/position (\d+)/)
    if (m) {
      const rows = src.slice(0, parseInt(m[1])).split('\n')
      return [rows.length - 1, rows[rows.length - 1].length]
    }
    return [0, 0]
  }

  function parse(src) {
    try {
      return JSON.parse(src)
    } catch (jsonError) {
      try {
        // older courses wrote JavaScript object literals instead of JSON
        return new Function('"use strict"; return (' + src + '\n)')()
      } catch (_) {
        jsonError.position = positionOf(src, jsonError.message)
        throw jsonError
      }
    }
  }

  function titleOf(spec) {
    const title = spec.title && (spec.title.text || spec.title)
    return Array.isArray(title) ? title.join(' ') : title
  }

  async function embed(chart) {
    if (chart.result) chart.result.finalize()
    chart.result = null

    const spec = Object.assign({}, chart.spec)
    // vega-embed turns the description into the aria-label of the chart
    if (!spec.description) spec.description = titleOf(spec) || 'Vega chart'

    const options = { renderer: 'svg' }
    if (isDark()) {
      options.theme = 'dark'
      options.config = { background: 'transparent' }
    }
    chart.result = await vegaEmbed(chart.el, spec, options)
  }

  function waitFor(id) {
    return new Promise(function (resolve, reject) {
      (function check(tries) {
        const el = document.getElementById(id)
        if (el) resolve(el)
        else if (tries > 0) setTimeout(check, 20, tries - 1)
        else reject(new Error('Vega: element #' + id + ' not found'))
      })(100)
    })
  }

  async function render(id, spec) {
    const el = await waitFor(id)
    for (const c of charts) {
      if (c.el === el || !c.el.isConnected) {
        if (c.result) c.result.finalize()
        charts.delete(c)
      }
    }
    el.textContent = ''
    const chart = { el: el, spec: spec, result: null }
    charts.add(chart)
    try {
      await embed(chart)
    } catch (e) {
      charts.delete(chart)
      throw e
    }
  }

  function showError(id, e) {
    const el = document.getElementById(id)
    if (!el) return
    const pre = document.createElement('pre')
    pre.setAttribute('role', 'alert')
    pre.style.color = '#c00'
    pre.style.whiteSpace = 'pre-wrap'
    pre.textContent = 'Vega: ' + e.message
    el.textContent = ''
    el.appendChild(pre)
  }

  // used by @Vega.run: never throws, shows errors in the chart's place
  async function show(id, src) {
    try {
      await render(id, parse(src))
    } catch (e) {
      showError(id, e)
    }
  }

  // redraw all visible charts when the learner toggles dark mode
  let dark = isDark()
  new MutationObserver(function () {
    if (dark === isDark()) return
    dark = isDark()
    for (const c of charts) {
      if (c.el.isConnected) embed(c).catch(console.warn)
      else charts.delete(c)
    }
  }).observe(document.documentElement, { attributes: true, attributeFilter: ['class'] })

  return { parse: parse, render: render, show: show }
})()
@end

@Vega.exec: @Vega.exec_(@uid)

@Vega.exec_
<script>
function ready() { return window.LiaVega && window.vegaEmbed }

function exec() {
  let spec
  try {
    spec = LiaVega.parse(`@'input`)
  } catch (e) {
    const pos = e.position || [0, 0]
    const err = new LiaError(e.message, 1)
    err.add_detail(0, e.message, 'error', pos[0], pos[1])
    throw err
  }
  LiaVega.render('vega_@0', spec)
    .then(function () { send.lia('LIA: stop') })
    .catch(function (e) {
      console.error('Vega: ' + e.message)
      send.lia('LIA: stop')
    })
  return 'LIA: wait'
}

// an importing course may run this before the template has loaded
function later(tries) {
  if (ready()) {
    try { exec() } catch (e) { console.error(e.message); send.lia('LIA: stop') }
  } else if (tries > 0) {
    setTimeout(later, 50, tries - 1)
  } else {
    console.error('Vega: the template could not be loaded')
    send.lia('LIA: stop')
  }
}

ready() ? exec() : (later(200), 'LIA: wait')
</script>

<div id="vega_@0" class="lia-vega"></div>
@end

@Vega.run: @Vega.run_(@uid,```@0```)

@Vega.run_
<div id="vega_@0" class="lia-vega"></div>
<script modify="false">
(function draw(tries) {
  if (window.LiaVega && window.vegaEmbed) {
    LiaVega.show('vega_@0', `@'1`).then(function () { send.lia('LIA: stop') })
  } else if (tries > 0) {
    setTimeout(draw, 50, tries - 1)  // the template is still loading
  } else {
    send.lia('Vega: the template could not be loaded', [], false)
  }
})(200)
'LIA: wait'
</script>
@end
-->

# Vega - Template

                         --{{0}}--
This template draws interactive [Vega](https://vega.github.io/vega) and
[Vega-Lite](https://vega.github.io/vega-lite) charts in
[LiaScript](https://liascript.github.io) courses. You write a chart as a JSON
specification, and the template renders it either as an editable code block
or directly on the slide.

* Vega-Lite examples:
  [vega.github.io/vega-lite/examples](https://vega.github.io/vega-lite/examples)
* Vega-Lite documentation:
  [vega.github.io/vega-lite/docs](https://vega.github.io/vega-lite/docs)
* This template on GitHub:
  [github.com/LiaTemplates/Vega](https://github.com/LiaTemplates/Vega)
* This document as a LiaScript course:
  [open it here...](https://liascript.github.io/course/?https://raw.githubusercontent.com/LiaTemplates/Vega/master/README.md)

                         --{{1}}--
There are three ways to use this template. The easiest is the `import`
statement in the header of your course. Use the version number for a fixed
release, or `master` for the latest one. You can also copy the definitions
into your own header, see the [last slide](#5), or clone this repository and
change it as you like.

                           {{1}}
1. Load the macros via `import:` in your course header, either a fixed release:

   `import: https://raw.githubusercontent.com/LiaTemplates/Vega/0.1.0/README.md`

   or always the latest version:

   `import: https://raw.githubusercontent.com/LiaTemplates/Vega/master/README.md`

2. Copy the definitions into your project

3. Clone this repository on GitHub


## `@Vega.exec`

                         --{{0}}--
Put the macro `@Vega.exec` below a JSON code block. The block becomes
editable, and the chart is drawn below it. Learners can change the
specification and run it again.

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v6.json",
  "description": "Tick plot of the daily precipitation in Seattle",
  "data": {"url": "https://vega.github.io/vega-lite/examples/data/seattle-weather.csv"},
  "mark": "tick",
  "encoding": {
    "x": {"field": "precipitation", "type": "quantitative"}
  }
}
```
@Vega.exec

---

                         --{{1}}--
Interaction works as well. Drag over the upper chart to select a time range,
and the lower chart zooms in.

``` json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v6.json",
  "description": "Seattle temperatures; brushing the overview zooms the detail chart",
  "data": {"url": "https://vega.github.io/vega-lite/examples/data/seattle-weather.csv"},
  "vconcat": [{
    "width": 480,
    "mark": "area",
    "encoding": {
      "x": {"field": "date", "type": "temporal", "scale": {"domain": {"param": "brush"}}, "title": ""},
      "y": {"field": "temp_max", "type": "quantitative", "title": "Max. temperature (°C)"}
    }
  }, {
    "width": 480,
    "height": 60,
    "mark": "area",
    "params": [{"name": "brush", "select": {"type": "interval", "encodings": ["x"]}}],
    "encoding": {
      "x": {"field": "date", "type": "temporal"},
      "y": {"field": "temp_max", "type": "quantitative", "axis": {"tickCount": 3, "grid": false}, "title": ""}
    }
  }]
}
```
@Vega.exec


## `@Vega.run`

                         --{{0}}--
Use `@Vega.run` to draw the chart directly, without showing its
specification. Write the macro behind the language name in the first line of
the code block.

```json @Vega.run
{
  "$schema": "https://vega.github.io/schema/vega-lite/v6.json",
  "description": "Average of b for the categories C, D and E",
  "data": {
    "values": [
      {"a": "C", "b": 2}, {"a": "C", "b": 7}, {"a": "C", "b": 4},
      {"a": "D", "b": 1}, {"a": "D", "b": 2}, {"a": "D", "b": 6},
      {"a": "E", "b": 8}, {"a": "E", "b": 4}, {"a": "E", "b": 7}
    ]
  },
  "mark": "bar",
  "encoding": {
    "y": {"field": "a", "type": "nominal"},
    "x": {
      "aggregate": "average",
      "field": "b",
      "type": "quantitative",
      "title": "Average of b"
    },
    "tooltip": [
      {"field": "a", "type": "nominal"},
      {"aggregate": "average", "field": "b", "type": "quantitative", "format": ".2f"}
    ]
  }
}
```

                         --{{1}}--
Full Vega specifications work, too. The `$schema` tells the template which
language you use.

```json @Vega.run
{
  "$schema": "https://vega.github.io/schema/vega/v6.json",
  "description": "A circle whose radius follows the slider",
  "width": 200,
  "height": 120,
  "signals": [
    {"name": "radius", "value": 40, "bind": {"input": "range", "min": 5, "max": 60, "step": 1}}
  ],
  "marks": [{
    "type": "symbol",
    "encode": {
      "enter": {"x": {"value": 100}, "y": {"value": 60}, "fill": {"value": "steelblue"}},
      "update": {"size": {"signal": "radius * radius * PI"}}
    }
  }]
}
```


## Accessibility, dark mode and errors

                         --{{0}}--
Every chart is drawn as SVG, with labelled axes and legends. Give it a
`description`: the template uses it as the name that screen readers announce. Without a description the template uses the
title of the chart, or simply "Vega chart". When a learner switches LiaScript
to dark mode, the charts are drawn again with the dark Vega theme.

* **`description`**: the accessible name of the chart; please always set it
* **Dark mode**: switch it in the settings, and the charts follow
* **Errors**: a syntax error in a `@Vega.exec` block is marked at its line in
  the editor; other errors appear in the console below the code. `@Vega.run`
  shows the error in place of the chart.

                         --{{1}}--
Try it: the specification below is missing a comma. Run it and look at the
marked line, then fix it.

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v6.json",
  "description": "Horsepower against miles per gallon",
  "data": {"url": "https://cdn.jsdelivr.net/npm/vega-datasets@2/data/cars.json"},
  "mark": "point"
  "encoding": {
    "x": {"field": "Horsepower", "type": "quantitative"},
    "y": {"field": "Miles_per_Gallon", "type": "quantitative"},
    "color": {"field": "Origin", "type": "nominal"},
    "shape": {"field": "Origin", "type": "nominal"}
  }
}
```
@Vega.exec


## Implementation

                         --{{0}}--
The macros only pass the specification and a unique id to the `LiaVega`
helper, which is defined once in `@onload`. If you copy the template into your
own header, copy the `@onload` block as well. The complete definitions are in
the [raw file](https://raw.githubusercontent.com/LiaTemplates/Vega/master/README.md)
of this document.

````html -header.md
script:   https://cdn.jsdelivr.net/npm/vega@6.4.2
          https://cdn.jsdelivr.net/npm/vega-lite@6.5.0
          https://cdn.jsdelivr.net/npm/vega-embed@7.5.0

@onload
window.LiaVega = (function () {
  …  // parse, render, show, dark-mode observer
})()
@end

@Vega.exec: @Vega.exec_(@uid)

@Vega.exec_
<script>
function ready() { return window.LiaVega && window.vegaEmbed }

function exec() {
  let spec
  try {
    spec = LiaVega.parse(`@'input`)
  } catch (e) {
    const pos = e.position || [0, 0]
    const err = new LiaError(e.message, 1)
    err.add_detail(0, e.message, 'error', pos[0], pos[1])
    throw err
  }
  LiaVega.render('vega_@0', spec)
    .then(function () { send.lia('LIA: stop') })
    .catch(function (e) {
      console.error('Vega: ' + e.message)
      send.lia('LIA: stop')
    })
  return 'LIA: wait'
}

// an importing course may run this before the template has loaded
function later(tries) {
  if (ready()) {
    try { exec() } catch (e) { console.error(e.message); send.lia('LIA: stop') }
  } else if (tries > 0) {
    setTimeout(later, 50, tries - 1)
  } else {
    console.error('Vega: the template could not be loaded')
    send.lia('LIA: stop')
  }
}

ready() ? exec() : (later(200), 'LIA: wait')
</script>

<div id="vega_@0" class="lia-vega"></div>
@end

@Vega.run: @Vega.run_(@uid,```@0```)

@Vega.run_
<div id="vega_@0" class="lia-vega"></div>
<script modify="false">
(function draw(tries) {
  if (window.LiaVega && window.vegaEmbed) {
    LiaVega.show('vega_@0', `@'1`).then(function () { send.lia('LIA: stop') })
  } else if (tries > 0) {
    setTimeout(draw, 50, tries - 1)  // the template is still loading
  } else {
    send.lia('Vega: the template could not be loaded', [], false)
  }
})(200)
'LIA: wait'
</script>
@end
````
