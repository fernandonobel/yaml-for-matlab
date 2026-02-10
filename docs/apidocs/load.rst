yaml.load()
===========

:code:`result = load(s, options)`
---------------------------------

Parse a YAML string into MATLAB data types.

- :code:`result = yaml.load(s)` parses the YAML document contained in the string :code:`s` and converts it into MATLAB data types.
- :code:`result = yaml.load(s, options)` allows control over the conversion behavior using name-value options.

Parameters
^^^^^^^^^^

- **s** (:code:`string`) --- YAML document to be parsed, provided as a string.

- **options.ConvertToArray** (:code:`logical`, :code:`default = false`) --- If true, YAML sequences are converted to non-cell MATLAB arrays whenever possible. For example, :code:`result = yaml.load(s, 'ConvertToArray', true)` or :code:`result = yaml.load(s, ConvertToArray=true)`.

Returns
^^^^^^^

- **result** (:code:`struct`, :code:`array`, :code:`cell` or :code:`scalar`) - MATLAB representation of the parsed YAML document, with types inferred from the YAML content.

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

  >> str = "{a: 1, b: [text, false]}";
  >> result = yaml.load(str)

  struct with fields:
    a: 1
    b: {["text"]  [0]}

.. seealso::
    
  :doc:`loadFile`, :doc:`dump`, :doc:`dumpFile`
