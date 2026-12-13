# House viewer

A 3D model for comparing a house as it is today with remodel ideas. It opens on the house today. Pick one option each for the front, back, patio and kitchen; that makes 48 mixes. The front options are steps: each one builds on the one before. The model turns to show what you picked and colors it orange for a moment. Switch between 3D and the floor plan. Each mix has its own link.

The ideas are concepts, not engineered plans.

`remodel-estimate.xlsx` is a rough, itemized cost estimate for each plan at market prices. It is not a bid.

`floor-plans/` has a letter-size PDF of every mix, at 1/8 inch = 1 foot when printed at actual size.

`index.html` is the viewer and `model.json` is the model. To run it on your own computer, serve this folder with any web server, for example `python -m http.server`.
