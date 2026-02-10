yaml.loadFile()
===============

:code:`result = loadFile(filePath, options)`
--------------------------------------------

Parse a YAML file into MATLAB data types.

- :code:`result = yaml.loadFile(filePath)` reads the YAML document stored at the :code:`filePath` and converts it into MATLAB data types.
- :code:`result = yaml.loadFile(filePath, options)` allows control over the conversion behavior using name-value options.

Parameters
^^^^^^^^^^

- **filepath** (:code:`string`) --- Path to the YAML file to be parsed.
- **options.ConvertToArray** (:code:`logical`, :code:`default = false`) --- If true, YAML sequences are converted to non-cell MATLAB arrays whenever possible. For example, :code:`result = yaml.load(s, 'ConvertToArray', true)` or :code:`result = yaml.load(s, ConvertToArray=true)`.

Returns
^^^^^^^

- **result** (:code:`struct`, :code:`array`, :code:`cell` or :code:`scalar`) --- MATLAB representation of the parsed YAML document, with types inferred

YAML-MATLAB data conversion
^^^^^^^^^^^^^^^^^^^^^^^^^^^
  
The following table summarizes the mapping from YAML types to MATLAB types:

+----------------------------+------------------------------------------+
| YAML type                  | MATLAB type                              |
+============================+==========================================+
| Sequence                   | cell (or array if ConvertToArray = true) |
+----------------------------+------------------------------------------+
| Mapping                    | struct                                   |
+----------------------------+------------------------------------------+
| Floating-point number      | double                                   |
+----------------------------+------------------------------------------+
| Integer                    | double                                   |
+----------------------------+------------------------------------------+
| Boolean                    | logical                                  |
+----------------------------+------------------------------------------+
| String                     | string                                   |
+----------------------------+------------------------------------------+
| Date (yyyy-mm-ddTHH:MM:SS) | datetime                                 |
+----------------------------+------------------------------------------+
| Date (yyyy-mm-dd)          | datetime                                 |
+----------------------------+------------------------------------------+
| null                       | 0-by-0 double                            |
+----------------------------+------------------------------------------+

Examples
^^^^^^^^

.. code-block:: matlab

  >> data.a = 1;
  >> data.b = {"text", false};
  >> yaml.dumpFile("test.yaml", data);
  >> yaml.loadFile("test.yaml")

  struct with fields:
    a: 1
    b: {["text"]  [0]}

.. seealso::
    
  :doc:`load`, :doc:`dump`, :doc:`dumpFile`
