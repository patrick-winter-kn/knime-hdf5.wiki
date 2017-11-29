| should work   | Java/HDF | Java/KNIME |
| :---:         | :---:    | :---:      |
| **File**      | w, r     |            |
| **Group**     | w, r     |            |
| **Dataset**   | w, r     |  w         |
| **Attribute** | w, r     |  w         |
| **All**       |          |            |

| to be updated | Java/HDF | Java/KNIME |
| :---:         | :---:    | :---:      |
| **File**      |          |            |
| **Group**     |          |            |
| **Dataset**   |          |            |
| **Attribute** |          |            |
| **All**       | d(1)     | r(2)       |

1 - if you want to create something which already exists, give the possibility to override (which should be used in createInstance() and not getInstance())

2 - still missing