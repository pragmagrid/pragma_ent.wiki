## perfSONAR installation

See the document of perfSONAR guide: [http://docs.perfsonar.net/install_centos_netinstall.html](http://docs.perfsonar.net/install_centos_netinstall.html).

## Participating in the centrally configured mesh for ENT

Ask ENT administrators to add your host in the central configuration file. Then, follow the instruction below.

Edit '/opt/perfsonar_ps/mesh_config/etc/agent_configuration.conf' and add the following lines.

    <mesh>
      configuration_url    https://raw.githubusercontent.com/pragmagrid/pragma_ent/master/resources/perfSONAR/perfSONAR-ent.json
    </mesh>

Run the following command.

    /opt/perfsonar_ps/mesh_config/bin/generate_configuration