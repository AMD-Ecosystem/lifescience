.. meta::
  :description: AMD Life Science toolkit is a collection of open-source software for high-performance data science applications built on the core ROCm platform.
  :keywords: AMD Life Science, life sciences

.. |br| raw:: html

   <br />

.. _rocm-ls-compat-matrix:

***************************************
AMD Life Science compatibility matrix
***************************************

.. note::

   Each component appears under the AMD Life Science release that last updated it. Components not listed under 26.11 are unchanged: hipCIM 26.06.00, MONAI 1.6.0 on ROCm, MONAI Model Zoo 26.08, and MONAILabel 0.8.5 (26.08), and geometric-nn-ops 1.0.0 (26.10).

The matrix lists AMD Life Science compatibility and system requirements across releases.

.. role:: version-start

.. table::
   :width: 65%
   :widths: 20 20 20 12 12 12
   :align: left
   :class: compat-matrix format-big-table

   +----------------------------+--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |  AMD Life Science version  |  Added or updated components         | AMD Instinct™ GPU | ROCm version | OS             | Python version            |
   +============================+======================================+===================+==============+================+===========================+
   | :version-start:`26.11`     | `NVFlare 2.8.1 (EA)                  | MI355X,           | 10.0.0       | Ubuntu 24.04,  | 3.12 (Ubuntu 24.04),      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI300X            |              | |br|           | |br|                      |
   |                            | nvflare/en/docs-26.11/>`_            |                   |              | Ubuntu 26.04   | 3.14 (Ubuntu 26.04)       |
   +                            +--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |                            | `minimap2 2.31                       | MI355X,           | 10.0.0       | Ubuntu 24.04,  | N/A                       |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           |              | |br|           |                           |
   |                            | minimap2/en/docs-26.11/>`_           | MI300X            |              | Ubuntu 26.04,  |                           |
   |                            |                                      |                   |              | |br|           |                           |
   |                            |                                      |                   |              | RHEL 9.8,      |                           |
   |                            |                                      |                   |              | |br|           |                           |
   |                            |                                      |                   |              | SLES 15.7      |                           |
   +                            +--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |                            | `DeepVariant 1.10.0 (EA)             | MI355X,           | 10.0.0       | Ubuntu 24.04   | 3.12                      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           |              |                |                           |
   |                            | deepvariant/en/docs-26.11/>`_        | MI300X            |              |                |                           |
   +                            +--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |                            | `genomics-toolkit 26.11 (EA)         | MI355X,           | 10.0.0       | Ubuntu 24.04   | 3.12                      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           |              |                |                           |
   |                            | genomics-toolkit/en/docs-26.11/>`_   | MI300X            |              |                |                           |
   +----------------------------+--------------------------------------+-------------------+--------------+----------------+---------------------------+
   | :version-start:`26.10`     | `geometric-nn-ops 1.0.0              | MI355X,           | 10.1.0,      | Ubuntu 24.04   | 3.12                      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           | 10.0.0       |                |                           |
   |                            | geometric-nn-ops/en/docs-26.10/>`_   | MI300X            |              |                |                           |
   +----------------------------+--------------------------------------+-------------------+--------------+----------------+---------------------------+
   | :version-start:`26.08`     | `hipCIM 26.06.00                     | MI355X,           | 10.0.0       | Ubuntu 24.04   | 3.12                      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           |              |                |                           |
   |                            | hipCIM/en/docs-26.08/>`_             | MI300X            |              |                |                           |
   +                            +--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |                            | `MONAI 1.6.0 on ROCm                 | MI355X,           | 10.0.0       | Ubuntu 24.04   | 3.12                      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           |              |                |                           |
   |                            | monai/en/docs-26.08/>`_              | MI300X            |              |                |                           |
   +                            +--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |                            | `MONAI Model Zoo 26.08 on ROCm (EA)  | MI355X,           | 10.0.0       | Ubuntu 24.04   | 3.12                      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           |              |                |                           |
   |                            | monai-model-zoo/en/docs-26.08/>`_    | MI300X            |              |                |                           |
   +                            +--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |                            | `MONAILabel 0.8.5 (EA)               | MI355X,           | 10.0.0       | Ubuntu 24.04   | 3.12                      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           |              |                |                           |
   |                            | monailabel/en/docs-26.08/>`_         | MI300X            |              |                |                           |
   +----------------------------+--------------------------------------+-------------------+--------------+----------------+---------------------------+
   | :version-start:`26.03`     | `hipCIM 25.10.00                     | MI355X,           | 7.2.0,       | Ubuntu 24.04   | 3.12                      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           | 7.0.2        |                |                           |
   |                            | hipCIM/en/docs-26.03/>`_             | MI300X            |              |                |                           |
   +                            +--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |                            | `MONAI 1.5.2 on ROCm                 | MI355X,           | 7.2.0,       | Ubuntu 24.04   | 3.12                      |
   |                            | <https://rocm.docs.amd.com/projects/ | MI325X,           | 7.0.2        |                |                           |
   |                            | monai/en/docs-26.03/>`_              | MI300X            |              |                |                           |
   +----------------------------+--------------------------------------+-------------------+--------------+----------------+---------------------------+
   | :version-start:`25.11`     | `hipCIM 25.10.00                     | MI300A            | 7.0.2        | Ubuntu 24.04   | 3.12                      |
   +                            + <https://rocm.docs.amd.com/projects/ +-------------------+--------------+----------------+---------------------------+
   |                            | hipCIM/en/docs-25.11/>`_             | MI325X            | 6.4.3        | Ubuntu 22.04   | 3.10                      |
   +                            +--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |                            | `MONAI 1.5.0 on ROCm (EA)            | MI300X            | 6.4.3        | Ubuntu 22.04   | 3.10                      |
   |                            | <https://rocm.docs.amd.com/projects/ |                   |              |                |                           |
   |                            | monai/en/docs-25.11/>`_              |                   |              |                |                           |
   +----------------------------+--------------------------------------+-------------------+--------------+----------------+---------------------------+
   | :version-start:`25.09`     | `hipCIM 25.04.00                     | MI325X            | 6.4.3        | Ubuntu 22.04   | 3.10                      |
   |                            | <https://rocm.docs.amd.com/projects  |                   |              |                |                           |
   |                            | /hipCIM/en/docs-25.09/>`_            |                   |              |                |                           |
   +                            +--------------------------------------+-------------------+--------------+----------------+---------------------------+
   |                            | `MONAI 1.5.0 on ROCm (EA)            | MI300X            | 6.4.3        | Ubuntu 22.04   | 3.10                      |
   |                            | <https://rocm.docs.amd.com/projects/ |                   |              |                |                           |
   |                            | monai/en/docs-25.09/>`_              |                   |              |                |                           |
   +----------------------------+--------------------------------------+-------------------+--------------+----------------+---------------------------+
   | :version-start:`25.06`     | `hipCIM 25.04.00                     | MI325X            | 6.4.3        | Ubuntu 22.04   | 3.10                      |
   |                            | <https://rocm.docs.amd.com/projects  |                   |              |                |                           |
   |                            | /hipCIM/en/docs-25.06/>`_            |                   |              |                |                           |
   +----------------------------+--------------------------------------+-------------------+--------------+----------------+---------------------------+

\(EA\) Early Access: the component is functional and supported but may have feature or platform limitations compared to a generally available release.
