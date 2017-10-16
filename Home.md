| should work   | Java/HDF | Java/KNIME |
| :---:         | :---:    | :---:      |
| **File**      | w, r     |            |
| **Group**     | w(1), r  |            |
| **Dataset**   | w        |            |
| **Attribute** | w        |            |
| **All**       |          |            |

1 - maybe add another class Hdf5Path to access the groups along the path  

| to be updated | Java/HDF | Java/KNIME |
| :---:         | :---:    | :---:      |
| **File**      |          |            |
| **Group**     |          |            |
| **Dataset**   | r(2)     | w(5)       |
| **Attribute** | r(3)     | w(6)       |
| **All**       | d(4)     | r(7)       |

2 - if there's already a dataset, find out its datatype  
3 - list the names of all attributes in a treeElement  
4 - if you want to create something which already exists, give the possibility to override (which should be used in createInstance() and not getInstance())  
5 - give the possibility to use more than one dataset at once (like in the dialog of Node ColumnFilter) and add all the names as Strings into a dataset  
6 - with Flow Variables  
7 - still missing