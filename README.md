# CY-Météo

The purpose of this school project is to treat a very big meteorological datas file and make some graphs to represent 
theses datas.

## Usage 

Usage command : ***./meteo-v1_0.sh --help***

Examples : 

 - ./meteo-v1_0.sh -f data.csv -F -p2 -w 
- ./meteo-v1_0.sh -f data.csv -F -p2 -w --avl 

Theses two commands generates the same result :
    - One graph reprenseting pression during time and 
    - One graph representing wind directions

Both in rhe specific timezone of France (-F)

## Examples

Generated graph for options : -p2 (pressure) -h (Altitude), -t3 (temperature), -m (Moisture) 

<div align="center">
  <img src="GRAPHS/p2_graph.png" alt="FLY-Z" width="48%"/>
  <img src="GRAPHS/h_graph.png" alt="FLY-Z" width="48%"/>
</div>

<div align="center">
  <img src="GRAPHS/t3_graph.png" alt="FLY-Z" width="48%"/>
  <img src="GRAPHS/m_graph.png" alt="FLY-Z" width="48%"/>
</div>

## Graphs

- Temperatures (`-t`) / pressures (`-p`) in mode 1 :
    Error bar chart with the station ID on the x-axis
    and the minimum, maximum and mean on the y-axis.

- Temperatures (`-t`) / pressures (`-p`) in mode 2 :
    Simple line diagram with the day and time of the 
    measurements on the x-axis and the average of the 
    measurements on the y-axis

- Temperatures (`-t`) / pressures (`-p`) in mode 3 :
    Multi-line diagram with days on the x-axis and 
    measured values on the y-axis.

- Wind (`-w`) :
    Vector diagram (oriented arrows) with the 
    abscissa corresponding to the longitude (West-East axis)
    and the ordinate corresponding to the latitude 
    (South-North axis).

- Altitude (`-h`) :
    Interpolated and coloured map diagram with the abscissa
    corresponding to longitude (West-East axis) and the ordinate
    corresponding to latitude (South-North axis).

- Moisture (`-m`) :
    Interpolated and coloured map diagram with the abscissa
    corresponding to longitude (West-East axis) and the ordinate
    corresponding to latitude (North-South axis).

## To Do 
- -t3 / -p3 option with sorting option `tab`



