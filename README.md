# EDEKA Truck Ops simulators

Three single-file interactive tools (open in any browser, no install):

- `EDEKA_CO2_Truck_Planner_dashboard.html`: part 1, 1-stop (x) vs 2-stop (y) pallets to minimise CO2, with demand, driver hours and a management minimum 1-stop share (Lauenau DC).
- `EDEKA_Store_Flow_Simulator.html`: part 2, Lauenau truck to one supermarket: buffers, bay, workers, Little's Law, Kingman.
- `EDEKA_Driver_Shift_Planner.html`: part 3, newsvendor model for how many driver shifts to roster per day; reads the CO2 planner's plan from the browser.
- `index.html`: start page linking all three.

Live site via GitHub Pages: Settings > Pages > Deploy from branch `main`, folder `/ (root)`.

Study project. Not an official EDEKA tool.
