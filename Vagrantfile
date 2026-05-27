Vagrant.configure("2") do |config|

  [
    ["database", "192.168.56.11", "VM-Database-KasRW"],
    ["backend", "192.168.56.10", "VM-Backend-KasRW"],
    ["frontend", "192.168.56.12", "VM-Frontend-KasRW"]
  ].each do |name, ip, hostname|

    config.vm.define name do |machine|
      machine.vm.box = "ubuntu/jammy64"

      machine.vm.hostname = hostname

      machine.vm.network "private_network", ip: ip

      machine.vm.provider "virtualbox" do |vb|
        vb.name = hostname
        vb.memory = 1024
        vb.cpus = 1
      end
    end
  end
end