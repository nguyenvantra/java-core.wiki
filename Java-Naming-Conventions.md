Below are some naming conventions of for java programming language. They must be followed while developing software in java for good maintenance and readability of code. Java uses **CamelCase** as a practice for writing names of methods, variables, classes, packages and constant.

* __Classes and interfaces__
    * Class names should be nouns, in mixed case with the first letter of each internal word capitalized. Interfaces name should also be capitalized just like class names.
    * Use whole words and must avoid acronyms and abbreviations.
    * Example:
    ```java
        interface  Bicycle {
        }

        class MountainBike implements Bicyle {
        }
    ```
* __Methods__
    * Methods should be verbs, in mixed case with the first letter lowercase and with the first letter of each internal word capitalized.
    * Example
    ```java
        void changeGear(int newValue);
        void speedUp(int increment);
        void applyBrakes(int decrement);
    ```
* __Variables__
    * Variable names should be short yet meaningful.
    * Should not start with underscore(‘_’) or dollar sign ‘$’ characters.
    * Should be mnemonic i.e, designed to indicate to the casual observer the intent of its use.
    * One-character variable names should be avoided except for temporary variables.
    * Common names for temporary variables are i, j, k, m, and n for integers; c, d, and e for characters.
    * Example
    ```java
        int speed = 0;
        String name = "darkness";
    ```
* __Constant variables__
    * Should be all uppercase with words separated by underscores (“_”).
    * There are various constants used in predefined classes like Float, Long, String etc.
    * Example
    ```java
        public static final String ROOT_URL = "www.abc.xyz";
        public static final float MIN_WIDTH = 4;
    ```
* __Packages__
    * The prefix of a unique package name is always written in all-lowercase ASCII letters and should be one of the top-level domain names, like com, edu, gov, mil, net, org
    * Subsequent components of the package name vary according to an organization’s own internal naming conventions.
    * Example
    ```java
        com.darkness
        java.lang
    ```
