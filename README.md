# FlowOS Radial

Root-cause drill-down for a holding group, drawn as a two-ring radial map. The focus sits in the centre, its direct links on the inner ring and one step further on the outer ring. Click any node to move it to the centre and follow a problem back to its cause. Time Blocking style, dark and light.

Live: https://yonaa.github.io/flowos-radial/

Three tabs sit beside the map:

- **Metric**: trend, gap and cause charts for the item in the centre.
- **Strategy**: a chain of up to six cards. Drag a card to close part of its gap, or a connector to change how much of that fix reaches the next step. It is a simple straight-line estimate, not a forecast.
- **Summary**: a short written brief with one bar chart, the biggest causes and the fixes under way.

**Demo data.** PT Sagara Group Tbk, its six subsidiaries, the people and every number are fictional. Real organisations (for example Bank Indonesia, Pertamina, ICIS, Salesforce) appear only as example data-source labels; the figures next to them are invented, not theirs.

## Run

Open `index.html` in a browser. It is a single self-contained file (vanilla JS, SVG, embedded Libre Franklin).

## Links to try

| Hash | View |
| --- | --- |
| (none) | Holding group |
| `#c-fnb` | One subsidiary |
| `#m-oee` | A metric with its causes and effects |
| `#e-mill-sid` | A root cause in another company |

claude.ai artifact: slug e8cc8b08-f198-4190-ad92-5a7897f1bb0a. Republish `index.html` there after every push.
