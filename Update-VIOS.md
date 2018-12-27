
Update VIOS:

updateios  -dev /diretorio/ -install -accept 


Realizar espelhamento do root vg : como garantia
alt_disk_copy -d hdisk2

Validar se as configurações do VIO estão salvas para o reboot:
odmget CuAt | grep -p vfc


Comando para instalar VIO pela linha de comando na hmc:
installios