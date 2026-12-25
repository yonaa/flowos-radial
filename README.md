# FlowOS Radial

Root-cause drill-down for a holding group, drawn as a two-ring radial map. The focus sits in the centre, its direct links on the inner ring and one step further on the outer ring. Click any node to move it to the centre and follow a problem back to its cause. Time Blocking style, dark and light.

Introduction: https://yonaa.github.io/flowos-radial/

Demo: https://yonaa.github.io/flowos-radial/demo/

Three tabs sit beside the map:

- **Metric**: trend, gap and cause charts for the item in the centre.
- **Strategy**: a chain of up to six cards. Drag a card to close part of its gap, or a connector to change how much of that fix reaches the next step. It is a simple straight-line estimate, not a forecast.
- **Summary**: a short written brief with one bar chart, the biggest causes and the fixes under way.

**View as** shows how access rules change the page for four roles: holding team, company director, finance head and company staff. Restricted items show a lock, a name and a status; confidential ones are not named; shares become Large, Medium or Small when a cause in the list is restricted. It only changes the display: every sample number is still in the page source, so do not reuse it as security. Which data counts as restricted is an example.

**Demo data.** PT Sagara Group Tbk, its six subsidiaries, the people and every number are fictional. Real organisations (for example Bank Indonesia, Pertamina, ICIS, Salesforce) appear only as example data-source labels; the figures next to them are invented, not theirs.

## Run

Open `demo/index.html` in a browser (`index.html` is the introduction). It is a single self-contained file (vanilla JS, SVG, embedded Libre Franklin).

## Zoom

The first view shows two rings. Scroll, pinch or use the buttons to zoom out to as many as seven, and drag to look around. From the third ring on, each item shows up to three causes that add to the gap, or two effects; the panel lists them all. A shared cause is drawn once, with several lines to it.

Check: `node check-zoom.mjs` (needs Playwright and Chrome) zooms, drags, pinches and opens every view.

## Links to try

| Hash | View |
| --- | --- |
| (none) | Holding group |
| `#c-fnb` | One subsidiary |
| `#m-oee` | A metric with its causes and effects |
| `#e-mill-sid` | A root cause in another company |

claude.ai artifact: slug e8cc8b08-f198-4190-ad92-5a7897f1bb0a. Republish `demo/index.html` there after every push.

## Spacing

Comfort or Compact, in the lines button beside the theme switch. Compact is the default with a mouse on a wide window; touch screens start on Comfort and phones always use it.

**No data:** a metric without a comparison for the month is grey ("No data"), never green, and does not count in a company's or domain's score.

**Phones** (up to 520 px wide) show one ring with larger labels. The next step opens on tap; full names are in the panel below.

Motion: the light pulse and rolling number, and the stretchy plan sliders follow ideas from [React Bits](https://reactbits.dev) (David Haz, MIT + Commons Clause), rewritten without React. They stay off when the device asks for reduced motion.
