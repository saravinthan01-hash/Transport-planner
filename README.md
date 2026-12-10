# EDEKA Truck Ops simulators

Three single-file interactive tools (open in any browser, no install):

- `EDEKA_CO2_Truck_Planner_dashboard.html`: step 1, x = FTL (2-stop) vs y = LTL (1-stop) pallets to minimise CO2, with demand, on-time (traffic) and driver-hours constraints, Day 1 views (frontier, pencil graph, shadow prices).
- `EDEKA_Dock_Planner.html`: step 2, Lauenau outbound docks: loaders and pick-ahead buffer for the morning wave (process diagram, capacity, Little's Law, Kingman).
- `EDEKA_Store_Flow_Simulator.html`: earlier step 2 (store unloading), kept for reference.
- `EDEKA_Driver_Shift_Planner.html`: step 3, newsvendor model for how many driver shifts to roster per day; reads the CO2 planner's plan from the browser.
- `index.html`: start page linking all three.

Live site via GitHub Pages: Settings > Pages > Deploy from branch `main`, folder `/ (root)`.

Study project. Not an official EDEKA tool.
