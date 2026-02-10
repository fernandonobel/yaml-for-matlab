YAML for MATLAB
===============

.. note::

   This website is an **independent documentation project** written by `Fernando N. Santos-Navarro <https://github.com/fernandonobel>`_. It documents the :code:`yaml` package, which is a separate software project developed and maintained by `Martin Koch <https://github.com/MartinKoch123>`_. For source code, releases, or issue tracking, please visit the `package repository <https://github.com/MartinKoch123/yaml>`_.

YAML for MATLAB is a user-focused documentation for the `yaml <https://github.com/MartinKoch123/yaml>`_ package for MATLAB. 

Its purpose it to help MATLAB users understand, adopt, and use YAML effectively in their tools and workflows by leveraging the :code:`yaml` package. To this end, the documentation follows the `Diatáxis framework <https://diataxis.fr/>`_ and includes tutorials, how-to guides, API reference and explanations designed to facilitate the adoption and effective use of YAML in MATLAB.

This documentation is written for and pinned to version 1.6.0 of the :code:`yaml` package.

About the package
-----------------

The `yaml <https://github.com/MartinKoch123/yaml>`_ package, developed by `Martin Koch <https://github.com/MartinKoch123>`_, allows you to read and write YAML files directly from MATLAB. It supports `YAML 1.1 <https://yaml.org/spec/1.1/>`_ and is compatible with MATLAB R2019b and newer.

Consider using this package if you want to:

- use YAML as a configuration format for MATLAB applications
- exchange structured data with other languages and tools
- store human-readable data files alongside your MATLAB projects.

The package is built on top of the `SnakeYAML v1.30 <https://bitbucket.org/snakeyaml/snakeyaml/src/master/>`_ Java library, wrapped in a MATLAB-friendly interface that requires no Java knowledge from the user.

Installation
------------

1. Download the package from one of the following sources:

   - `GitHub Repository <https://github.com/MartinKoch123/yaml>`_
   - `MATLAB File Exchange <https://www.mathworks.com/matlabcentral/fileexchange/106765-yaml>`_

2. Place the ``+yaml`` folder in a directory of your choice.
3. Add that directory to your MATLAB path.

Scope of this documentation
---------------------------

To avoid confusion about responsibilities, this project has the following scope:

- **YAML for MATLAB.** Focuses exclusively on improving accessibility, learning, and long-term usability through comprehensive documentation, examples, and tutorials.

- **YAML package.** Contains the source code, implementation logic, and release management.

**Support Channels:**

- **Documentation Issues.** Typos, unclear explanations, or missing examples in *this* documentation should be reported to the `documentation repository <https://github.com/fernandonobel/yaml-for-matlab>`_.

- **Code Issues.** Bugs, feature requests, or contributions related to the :code:`yaml` package itself should be submitted to the `package repository <https://github.com/MartinKoch123/yaml>`_.

Credits and License
-------------------

- **Documentation Author:** `Fernando N. Santos-Navarro <https://github.com/fernandonobel>`_
- **Package Author:** `Martin Koch <https://github.com/MartinKoch123>`_
- **License:** Both YAML for MATLAB and :code:`yaml` are released under the `MIT License <https://opensource.org/licenses/MIT>`_

.. toctree::
   :hidden:

   Home <self>
   Tutorials <tutorials/index>
   How-to Guides <how_to/index>
   API Reference <apidocs/index>
   Explanations <explanations/index>
   Documentation Repository <https://github.com/fernandonobel/yaml-for-matlab>
   Package Repository <https://github.com/MartinKoch123/yaml>
