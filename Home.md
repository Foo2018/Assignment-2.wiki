# Assignment Two - Code Smells
## 1.	Bad Smell One
### Code Smell Name: 
Long Method
### Location:
umlify2 > Extractor.py > Class name – Extractor() > Method name - _data_extraction() > Lines 48 - 84 
### Reasons: 
* Longer than the recommended 10 lines – It has 36 lines
* Code grew in length as more and more search features were added. 
* The code is hard to follow as there are a number of ‘if’ and ‘elif’ statements each of which has a separate purpose
* It will be much easier to read the method code and follow what it is doing with properly named methods, broken down into smaller chunks
* Because the code is complicated to follow due to its length it is going to be the hardest to maintain and the most susceptible to having errors introduced into it. It is a critical part of the extractor feature so should something go wrong the result is fatal for module. It is therefore the worst of the three smells I have identified.
### Refactoring strategies/ approaches
In order to reduce the size of the method I will be using;
* **Extract methods**: I have identified 5 areas within the  _data_extraction() code that would benefit from being extracted out as methods thus reducing the original method size. These are:
  * Lines 51 - 53. This area provides functionality to search a line of text and extract class, function and attribute names. It then gives feedback as to which has been found
  * Lines 55 - 56. This provides functionality that creates a Component object and names it as the discovered class name
  * Lines 57 - 65. This area provides the ability to search for object parent names and also creates a new stub object where a parent class is not known to the program.
  * Lines 67 - 74. Functionality to place a function name into the correct component object and also error capture if that component object has not been created yet
  * Lines 76 - 84  Functionality to place a attribute name, type and default value into the correct component object and also error capture if that component object has not been created yet 
### Result:
* Five methods were extracted (Lines numbers the method replaced, followed by method name):
  * Lines 51 - 53 - `class_parameter_extractions`
  * Lines 55 - 56 - `_set_class_name()`
  * Lines 57 - 65 - `_class_parent_name_handling()`
  * Lines 67 - 74 - `_place_function_name_in_component_object()`
  * Lines 76 - 84 - `_place_attribute_name_and_default_value_in_dictionary`
* As a result of refactoring the _data_extraction method within the Extractor class I was able to reduce the size of that method from 36 to 11 lines. A considerable reduction and it is now a very easily maintainable method. 
* By extracting chunks of code into their own methods and then giving those methods very descriptive names and renaming existing variables I not only removed explanatory commenting (A bad smell in its own right) but I made the code much more readable. For example:
`elif is_attribute_name: self._place_attribute_name_and_default_value_in_dict(is_attribute_name, line)` can be read directly from the code as "if is attribute name place attribute name and default value in dictionary". This is much clearer and easier to understand. Again this aids maintainability and understanding of the code.


## 2.	Bad Smell Two
### Name:
Large Class
### Location:
umlify2 > Extractor.py > Class name – Extractor() > Lines 17 - 175 
### Reasons: 
* The Extractor class is currently a lengthy class with 11 methods 
* The number of methods will increase once the method extraction for bad smell one is completed
* There are two obvious parts to the current class. Methods that place items in Component objects/ dictionaries and those that search text for relevant class diagram categories
* There is potential for further types of data extraction to be required if more functionality is required in the future, for example extracting accessibility data. This will then increase the number of methods that undertake text search. By placing the two parts into separate classes this avoids one large bloated class and improves the maintainability of the classes.
* This is the second worst smell of the three I have identified. A lengthy class has been created and is an effort to read and understand in its entirety. Splitting into two classes will improve readability, therefore maintainability.   
### Refactoring strategies/ approaches
* **Extract Class**: This class effectively does the work of two. There are two clear areas of functionality.
1. Collate class properties such as class names, function names and attribute names, values and types into dictionaries and ultimately component objects. This was initially handled by the:
   *  `_data_extraction()` method.

   After refactoring to clear the 'Long Class" smell the following methods were extracted and added to the Extractor class 
   to also deal with data collation:
    * `class_parameter_extractions()`
    * `_set_class_name()`
    * `_class_parent_name_handling()`
    * `_place_function_name_in_component_object()`
    * `_place_attribute_name_and_default_value_in_dictionary`  
 
2. The second area of functionality for the class is searching input text for those class properties and returning the results. This is handled by:
   * `_regex_search()`
   * `_extract_class()`
   * `_extract_parents()`
   * `_extract_functions()` 
   * `_extract_attributes()`
   * `_extract_defaults_data_types()`
   * `_extract_attribute_defaults()`
   * `_extract_attribute_data_types()`
   

### Result

## 3.	Bad Smell Three
### Name:
Switch Statements
### Location: umlify2 > Extractor.py > Class name – Extractor() > Method name - _data_extraction() > Lines 48 - 84 
### Reasons: 

### Refactoring strategies/ approaches
### Result


## 4.	Bad Smell Four –

### Name:
Duplicate Code

