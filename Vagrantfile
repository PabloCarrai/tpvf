Vagrant.configure("2") do |config|
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
    config.vbguest.no_install  = true
  end

  config.vm.box = "ubuntu/jammy64"

  config.vm.network "public_network"

  config.vm.provision "shell", inline: <<-SHELL
    echo "¡No te da la nafta!" > /tmp/hola.txt
    apt update && apt install -y nginx
    systemctl start nginx
  SHELL
end
