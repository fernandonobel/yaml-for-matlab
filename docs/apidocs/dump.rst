yaml.dump()
===========

:code:`result = yaml.dump(data, style)`
------------------------------

Serialize MATLAB data to a YAML string.

- :code:`result = yaml.dump(data)` converts a MATLAB variable :code:`data` into a YAML-formatted string.
- :code:`result = yaml.dump(data, style)` applies a specific YAML formatting style.

Parameters
^^^^^^^^^^

- **data** (:code:`any`) --- The MATLAB variable to be serialized.
- **style** (:code:`{'auto', 'block', 'flow'}`, :code:`default = 'auto'`) --- Output style for YAML sequences and mappings:

  - :code:`'auto'` : Automatically choose best fit.
  - :code:`'block'` : Human-readable multi-line (standard YAML).
  - :code:`'flow'`: Compact inline style (JSON-like).

Returns
^^^^^^^

- **result** (:code:`string`) --- A string containing the serialized YAML document.

MATLAB-YAML data conversion
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The following table describes how MATLAB types are translated to YAML:

+------------------------+-----------------------+
| MATLAB type            | YAML type             |
+========================+=======================+
| 1D cell array          | Sequence              |
+------------------------+-----------------------+
| 1D non-scalar array    | Sequence              |
+------------------------+-----------------------+
| 2D/3D cell array       | Nested sequences      |
+------------------------+-----------------------+
| 2D/3D non-scalar array | Nested sequences      |
+------------------------+-----------------------+
| struct                 | Mapping               |
+------------------------+-----------------------+
| scalar single/double   | Floating-point number |
+------------------------+-----------------------+
| scalar int8/../int64   | Integer               |
+------------------------+-----------------------+
| scalar uint8/../uint64 | Integer               |
+------------------------+-----------------------+
| scalar logical         | Boolean               |
+------------------------+-----------------------+
| scalar string          | String                |
+------------------------+-----------------------+
| char vector            | String                |
+------------------------+-----------------------+
| any 0-by-0 value       | null                  |
+------------------------+-----------------------+
                                                                      
Array conversion can be ambiguous. To ensure consistent conversion
behaviour, consider manually converting array data to nested 1D cells
before converting it to YAML.

Examples
^^^^^^^^

.. code-block:: matlab

  >> data.a = 1;
  >> data.b = {"hello", false};
  >> str = yaml.dump(data)

  "a: 1.0
  b: [hello, false]
  "

.. seealso::
    
  :doc:`dumpFile`, :doc:`load`, :doc:`loadFile`
