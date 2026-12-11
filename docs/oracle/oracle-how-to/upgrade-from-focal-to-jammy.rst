.. meta::
   :description:  Learn how to upgrade Ubuntu from 20.04 to 22.04 on Oracle Cloud. Includes manual intervention steps and best practices.

.. _upgrade-from-focal-to-jammy:

Upgrade from Ubuntu 20.04 LTS (Focal) to 22.04 LTS (Jammy)
==========================================================

This guide describes the process of upgrading an Oracle Cloud instance from Ubuntu 20.04 LTS (Focal) to Ubuntu 22.04 LTS (Jammy) and what to expect during the upgrade.

General advice
---------------

Choose an upgrade method based on whether your deployment is automated or requires manual configuration.

For automated deployments, we recommend redeploying with new Jammy instances instead of upgrading from Focal.

For systems that are difficult to recreate and require manual configuration, use `do-release-upgrade <https://manpages.ubuntu.com/manpages/jammy/en/man8/do-release-upgrade.8.html>`_. See the :ref:`Manual intervention steps <manual intervention oracle>` below.

For the next upgrade step, see :ref:`Upgrade from Ubuntu 22.04 LTS to 24.04 LTS <upgrade-from-jammy-to-noble>`.

.. warning:: Avoid apt lock conflicts

   Oracle images run ``oracle-cloud-agent`` services that may conflict with the ``do-release-upgrade`` process. To avoid problems, stop the ``oracle-cloud-agent`` and ``unified-monitoring-agent`` services::

      $ sudo snap stop oracle-cloud-agent

      $ sudo systemctl stop unified-monitoring-agent

   These services restart automatically after you reboot to complete the upgrade.


.. _manual intervention oracle:

Manual intervention steps
-------------------------

During the upgrade, you'll need to respond to several prompts.

Additional SSH daemon
~~~~~~~~~~~~~~~~~~~~~

Upgrading over SSH carries a risk of losing access if the SSH daemon fails. To mitigate this risk, the upgrade starts an additional SSH daemon on a different port as a backup.

The prompt explains that an additional SSH daemon will start and lets you continue or cancel the upgrade.

.. image:: upgrade-from-focal-to-jammy-images/0_additional_ssh_daemon.png
   :align: center


Optional firewall rules for additional SSH daemon
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you use a firewall, it may block the backup SSH daemon's port. The port is not opened automatically, as doing so could pose a security risk. You can run the provided command to open the port, then press Enter to continue.

.. image:: upgrade-from-focal-to-jammy-images/1_firewall_for_additional_ssh.png
   :align: center


Start the upgrade
~~~~~~~~~~~~~~~~~
Before the upgrade starts, the installer displays a final prompt listing the number of changes and estimated completion time. After the upgrade starts, you cannot cancel it. At this stage, you can continue the upgrade, cancel it, or view more details.

.. image:: upgrade-from-focal-to-jammy-images/2_start_upgrade.png
   :align: center
   

Restart services automatically
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Some services must be restarted when their libraries are upgraded. You can allow the installer to restart services automatically during the upgrade. If you select **No**, the installer will ask which services to restart after each library upgrade.

.. image:: upgrade-from-focal-to-jammy-images/3_restart_services.png
   :align: center


Modified iptables configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Canonical makes changes to ``/etc/iptables/rules.v4`` and ``/etc/iptables/rules.v6`` for Oracle images. During the upgrade, you'll be asked whether to save the current IPv4 and IPv6 rules, even if you haven't changed them. If you've added iptables rules and want to keep them, select **Yes**. If you select **No**, the upgrade keeps the existing ``rules.v4`` and ``rules.v6`` files, including Canonical's changes, unless you've modified those files.

.. image:: upgrade-from-focal-to-jammy-images/4_ipv4_save_rules.png
   :align: center


.. image:: upgrade-from-focal-to-jammy-images/5_ipv6_save_rules.png
   :align: center


Modified SSH daemon configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Canonical makes changes to ``/etc/ssh/sshd_config`` for Oracle Cloud images. During the upgrade, a prompt notifies you that a newer version of ``sshd_config`` is available. You'll be asked if you want to keep the existing modified version, use the default one from the new upgrade, or take a different action.

.. image:: upgrade-from-focal-to-jammy-images/6_sshd_modified_config.png
   :align: center


Remove obsolete packages
~~~~~~~~~~~~~~~~~~~~~~~~

An obsolete package is no longer available from any configured APT source. Removing obsolete packages is usually safe and recommended. Before removing obsolete packages, the installer will ask you to choose **Yes**, **No**, or **More details**.

.. image:: upgrade-from-focal-to-jammy-images/7_remove_obsolete.png
   :align: center


Restart to finish the upgrade
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Finally, restart the instance to apply the remaining upgrade changes. If you select **No**, check ``/var/run/reboot-required.pkgs`` to see which packages require a reboot.

.. image:: upgrade-from-focal-to-jammy-images/8_finish_upgrade.png
   :align: center

