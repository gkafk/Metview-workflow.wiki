Pythonics is the directory where python scripts are stored. 

[Coastlines.py](https://github.com/gkafk/Metview-workflow/blob/main/Pythonics/Coastlines.py) contains the coastline's objects to be used.

[Contours.py](https://github.com/gkafk/Metview-workflow/blob/main/Pythonics/Contours.py) contains the contouring objects to be used.

[Geoviews.py](https://github.com/gkafk/Metview-workflow/blob/main/Pythonics/Geoviews.py) contains the map areas and so on.

[globalVariables.py](https://github.com/gkafk/Metview-workflow/blob/main/Pythonics/globalVariables.py) contains the configuration of the forecasting map products we need to create.

[products.py](https://github.com/gkafk/Metview-workflow/blob/main/Pythonics/products.py) is the file where product functions and configuration and object dictionaries are created to be used by panel.py and plot_images.py scripts.

[plot_images.py](https://github.com/gkafk/Metview-workflow/blob/main/Pythonics/plot_images.py) is the script that creates forecasting map images in the folder **images**. It is fired from crontab jobs, according to daily downloaded ECMWF RUNS.

[panel.py](https://github.com/gkafk/Metview-workflow/blob/main/Pythonics/panel.py) opens graphical panel for viewing products.
![panel image](https://github.com/gkafk/Metview-workflow/blob/main/panel.png)

By **Choose Product** button

![image](https://user-images.githubusercontent.com/64424891/209721946-281a398c-12e0-4951-a465-e3befe27e4b8.png)

calls metview plot interface with default configuration to show the product.
For showing the same product with different configuration (map, contour etc) push button **Products**.

**Cross Section** part 

![image](https://user-images.githubusercontent.com/64424891/209722752-205e81e2-fb4d-42c2-b45b-1696cb0895e8.png)

creates the cross section map between two selected airports or by typing 2 point coordinates split with comma in Line coordinates box.
![image](https://user-images.githubusercontent.com/64424891/209723084-d58c1d8b-caa1-4cef-80af-f7f8810a88e8.png)

**Meteograms** part

![image](https://user-images.githubusercontent.com/64424891/209723368-9dfe02a0-ff4b-4a3b-b72c-71a67667c5f0.png)

creates the meteogram of the selected airport or typed coordinates in box for selected number of days.

![image](https://user-images.githubusercontent.com/64424891/209723498-2512a4f2-7323-4885-b27c-c59b0ef54d9c.png)

[route_weather.py](https://github.com/gkafk/Metview-workflow/blob/main/Pythonics/route_weather.py) script creates the cross section images between 2 airports for steps specified.
