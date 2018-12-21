Welcome to the OpenModelica wiki!

Linux Mint Install

To install OpenModelica on Linux Mint, you initially perform an install for Ubuntu and then modify the Linux Mint code name to match the Ubuntu code name.

This is a list of mappings of the Linux Mint code name to the Ubuntu code name (to be used in later steps):

Linux Mint 17.3 (Rosa) = Ubuntu 14.04 (Trusty): rosa = trusty

Linux Mint 18 (Sarah) = Ubuntu 16.04 (Xenial): sarah = xenial

Linux Mint 19 (Tara) = Ubuntu 18.04 (Bionic): tara = bionic

Click Here for a full list of Linux Mint History and the mappings with Ubuntu.

Step

Action

1

Run this script in a terminal:

for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` nightly"; done | sudo tee /etc/apt/sources.list.d/openmodelica.list

2

To change the repository URL in Linux Mint:

On the Linux Mint main screen select:
'Menu | Search Bar | Software Sources (type in password) | Additional repositories | Select 'Openmodelica' | Edit URL'
Change the Linux Mint name (for example, rosa) to the corresponding Ubuntu name (for example, trusty) as in the list at the top of this table; that is: 
     deb http://build.openmodelica.org/apt rosa nightly 
     deb http://build.openmodelica.org/apt trusty nightly
Click on the OK button
3

Select 'Openmodelica(Sources)'| Edit URL
Change the Linux Mint name according to the list at the top of the table
For example, change the Linux Mint name rosa to the corresponding Ubuntu name trusty
Click on the OK button
4

To update and install OpenModelica, run these scripts in a terminal:

sudo apt-get update

sudo apt-get install openmodelica

sudo apt-get install omlib-.* # Installs optional Modelica libraries (most have not been tested with OpenModelica)

#Libraries

https://www.modelica.org/libraries

Exemplos: 

Modelica-Arduino --> fazer download, descomprimir e depois no programa importar livraria

Livros: GITHUB
https://github.com/tbeu/PraxisSimulationstechnik
https://github.com/christiankral/HanserModelica/tree/master/HanserModelica