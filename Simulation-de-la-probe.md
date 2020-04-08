# Choix de la fréquence
Pour déterminer la fréquence que nous allons appliquer sur notre probe, nous nous référons au datasheet du uC. Le convertisseur AD du uC fonctionne à une fréquence MAXIMALE de **200k sample par seconde.** Nous pouvons donc prendre une marge de sécurité et dire que nous allons travailler au maximum à 100k sample par seconde. Des conversions sont effectuées sur deux canaux, donc au final le signal est échantillonné à **50k sample par seconde (une conversion chaque 20us).**
De ce fait, nous avons choisis une fréquence de **5kHz** ce qui veut dire que nous pouvons échantillonner notre signal 10 fois notre signal par période.
<p align="center"> 
<img src="https://github.com/HEVS-ELN/eln1-project-2020-wild-penguins/blob/master/images/plotInterp1.png?raw=true">
</p>

# Simulation sur LtSpice (@5kHz)
<p align="center"> 
<img src="https://github.com/HEVS-ELN/eln1-project-2020-wild-penguins/blob/master/images/SimulGraph5Khz.png?raw=true">
</p>
<p align="center"> 
<img src="https://github.com/HEVS-ELN/eln1-project-2020-wild-penguins/blob/master/images/SimulSchematic5KHz.png?raw=true">
</p>
