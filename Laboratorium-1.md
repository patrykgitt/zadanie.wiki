# zadanie
### Paczka zawiera 
* program nadawca.cpp który służy do sterowania żółwiem za pomocą klawiszy w,a,s,d.
* plik uruchomienie.launch uruchamiający węzeł żółwia i węzeł sterowania
### Jak używać?
* Paczkę należy umieścić w catkin_ws/src
* Zainicjować przestrzeń roboczą poleceniem
> catkin_make
* Sourcować plik
> source devel/setup.bash
* Uruchomic `roscore`
> roscore
* Użyć roslaunch
> roslaunch zadanie uruchomienie.launch
### Jak działa program?
Program nadawca publikuje wiadomości w topicu typu cmd_vel.
`linear: 
  x: 2.0
  y: 0.0
  z: 0.0
angular: 
  x: 0.0
  y: 0.0
  z: 0.0
---`
Sim nasłuchuje na taki typ wiadomości i odpowiednio na nie reaguje, zmieniając położenie i/lub orientację żółwia.

Sterowanie:
a - lewo
s - tył
d - prawo
W - góra

![](http://images.tinypic.pl/i/00885/41yxx24ggk1n.png)
### nadawca.cpp
Program korzysta z biblioteki `termios.h` która zapewnia interfejs do obsługi asynchornicznej komunikacji z terminala. Używamy funkcji `tcgetattr` i `tcsetattr` oraz struktur `termios`. Np. jeśli odczytany za ich pomocą znak to w, to do obiektu `geometry_msgs::Twist` wpisujemy `msg.linear.x=2.0` i publikujemy wiadomość. 

