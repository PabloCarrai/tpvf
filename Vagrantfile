Vagrant.configure("2") do |config|
  # Usa una imagen ligera de Ubuntu 22.04
  config.vm.box = "ubuntu/jammy64"
  
  # Configuración de red (DHCP)
  config.vm.network "public_network"
  
  # Provisionamiento con Shell
  config.vm.provision "shell", inline: <<-SHELL
    echo "¡No te da la nafta!" > /tmp/hola.txt
    apt update && apt install -y nginx
    systemctl start nginx
  SHELL
end
