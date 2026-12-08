.. meta::
   :description:  Learn about Canonical's Ubuntu image offerings on Oracle Cloud, including a custom kernel, and two image types - server and minimal.

.. _canonical-offerings:

Canonical's offerings on Oracle Cloud
=====================================

Canonical offers server and minimal server images for Oracle Cloud.

Ubuntu images
-------------

Canonical produces fully optimized Oracle Cloud images that provide a stable base image for running workloads. The two main types of images are:

* **Server images:** General-purpose customized images that include the necessary drivers and kernel modifications to run smoothly in the Oracle Cloud environment. These images launch with the oracle-cloud-agent pre-installed, featuring plugins that collect performance metrics, install OS updates, and perform other instance management tasks.

* **Minimal server images:** These are images designed for automated deployment at scale and have a reduced default package set. They are much smaller, boot faster, and require fewer security updates over time due to the fewer installed packages.

Both image types are available for AMD64 and ARM64 (Ampere) processors. The minimal images for ARM64 are only available from Ubuntu 22.04 LTS onwards.

Canonical builds and tests the images regularly to catch package-related issues and regressions. Canonical then shares the images privately with Oracle, which publishes them on the cloud platform once a month.

A single image type is validated for both virtual machines and bare metal, providing a consistent experience.

Ubuntu images on Oracle Cloud also support confidential computing on AMD EPYC™ shapes (E3, E4, and E5). This provides hardware-level memory encryption using AMD SEV for VMs and AMD TSME for bare metal instances. For details on enabling this feature, refer to :ref:`enable-confidential-computing`.

For instructions on finding these images, see :ref:`find-ubuntu-images`.


Optimizations for Oracle Cloud
------------------------------

The images support the following options:

* Boot firmware - boot with BIOS or UEFI (preferred). ARM64 images only support UEFI boot.
* Launch modes - support for both PARAVIRTUALIZED and NATIVE launch modes.  
* Network interfaces - support for VFIO and PARAVIRTUALIZED modes.
* Boot volume -  allows booting through iSCSI or PARAVIRTUALIZED storage.

The customizations include NVMe tunings, iSCSI configurations to allow instances to boot from iSCSI backend when appropriate, logging improvements, iptables and udev configurations specific to Oracle Cloud platform, among others.


Kernel optimizations
--------------------

Ubuntu images available on Oracle Cloud run the ``linux-oracle`` kernel by default. Additional kernel variants are also offered by Canonical, as described in the next section.

By default Ubuntu images use a **rolling kernel model**, which provides the latest upstream bug fixes and performance improvements around task scheduling, I/O scheduling, networking, hypervisor guests and containers. A rolling kernel model transitions the default linux-oracle kernel from one base version to the next as part of its regular patching cycle. That new kernel, called the HWE Kernel (Hardware Enablement Kernel) is the kernel of the latest Ubuntu release.

For example, an Ubuntu 22.04 LTS instance launched in 2022 would run the 5.15 kernel by default. As newer Ubuntu releases became available, the linux-oracle kernel advanced to the kernel version of the latest release. An Ubuntu 22.04 LTS instance launched later may run kernel 6.5 or the newer 6.8, depending on its launch date. Additionally, all running instances receive kernel updates automatically when they reboot. This means that even instances that were launched earlier will eventually receive the updated kernels.

For more details about the rolling kernel model, refer to the `Ubuntu kernel release cycle`_ and the relevant `installation options`_.

To stay on the LTS release's base kernel, install the corresponding ``linux-oracle-lts-<release>`` variant. It will continue to receive support and updates for the full LTS period. See the next section for an example.


Kernel variants
~~~~~~~~~~~~~~~

Canonical provides different kernel variants, all optimized for Oracle Cloud. They are available in the APT archives, and can be installed with the ``apt install`` command.

For x86_64 instances, the variants available are:

* ``linux-oracle-lts-<release>``: Where <release> is replaced by an LTS Ubuntu version, such as 18.04, 20.04, 22.04 or 24.04. This kernel does not roll and remains on the original Ubuntu release kernel. For example, ``linux-oracle-lts-22.04`` will always point to the 5.15 kernel for the life of Ubuntu 22.04 LTS.
* ``linux-oracle-edge``: The -edge kernel provides early access to the next HWE kernel. It is fully supported, but is less exposed to real world use cases since it is relatively new. It eventually transitions to the linux-oracle kernel. It can for instance be used for testing the upcoming kernels in your specific environment.

For ARM64 instances, we have four variants - the two mentioned above for x86_64 instances and two more:

* ``linux-image-oracle-64k``: This variant uses 64k memory pages by default (instead of the usual 4k memory pages). It is known to improve performance in high-memory ARM64 based instances, such as the Grace Hopper platform. It is not meant for general use cases as it can cause issues with low memory instance types.

* ``linux-image-oracle-64k-edge``: This variant provides early access to the next HWE kernel that is configured to use 64k memory pages by default.



.. _Ubuntu kernel release cycle: https://ubuntu.com/about/release-cycle#ubuntu-kernel-release-cycle
.. _`installation options`: https://ubuntu.com/kernel/lifecycle
