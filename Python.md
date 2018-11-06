Quem tiver RuimWindows tem mais trabalho porque necessita de ir à internet e instalá-lo.

Depois executar os seguintes comandos no terminal instala também o Jupyter notebook (em http://jupyter.org/install) e provavelmente todos os pacotes necessários. Neste momento deve-se usar o Python 3.X. Pode-se também para ser ainda mais fácil instalar [https://www.anaconda.com/download/](Anaconda).

sudo su -
apt-get update
apt-get install python3-matplotlib
apt-get install python3-scipy
pip3 install --upgrade pip
reboot
sudo pip3 install jupyter

apagar os pacotes descarregados para libertar espaço:
sudo apt-get clean