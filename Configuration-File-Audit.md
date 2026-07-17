# OpenNebula Configuration Files Audit

The OpenNebula configuration files are listed [here in the documentation](https://github.com/OpenNebula/one-docs/blob/master/content/software/upgrade_process/configuration_management_ee/appendix.md). This markdown document contains a Hugo shortcode that generates the table rendered in the documentation from a [corresponding CSV named config_files.csv](https://github.com/OpenNebula/one-docs/blob/master/assets/tables/config_files.csv) located in `assets/tables/`.

A [Python script](https://github.com/OpenNebula/one-docs/blob/master/scripts/compare_config_files.py) is provided in the `scripts/` directory to cross reference the config files listed in the CSV table with the config files present in `/etc/one` in an OpenNebula Front-end installation. During each release cycle, this script should be executed within an OpenNebula Front-end deployment using the latest packages from the release to ensure that all configuration files are covered in the table. 

Instructions:

1. Prepare a fresh server with Ubuntu 24.04 (either a VM or bare-metal server)
2. Install OpenNebula using the Enterprise Edition instructions, either [use miniONE](https://docs.opennebula.io/7.2/software/installation_process/frontend_installation/automated/) with the --enterprise option or the [manual installation with Enterprise repositories](https://docs.opennebula.io/7.2/software/installation_process/frontend_installation/opennebula_repository_configuration_ee/).
3. Install additional packages:
   * [Prometheus](https://docs.opennebula.io/7.2/product/cloud_system_administration/prometheus/install/)
4. Download or copy the [Python script](https://github.com/OpenNebula/one-docs/blob/master/scripts/compare_config_files.py) and the [config files CSV](https://github.com/OpenNebula/one-docs/blob/master/assets/tables/config_files.csv) onto the OpenNebula Front-end instance.
5. Run the script: `python3 compare_config_files.py config_files.csv`. The script will highlight any configuration files located in the CSV and not in `/ect/one/` and vice versa.
6. Investigate missing or unkown configuration files with the engineering team to confirm deprecation or new configuration.  

