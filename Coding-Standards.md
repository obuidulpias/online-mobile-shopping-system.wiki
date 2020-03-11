A coding standard gives a uniform appearance to the codes written by different engineers.It improves readability, and maintainability of the code and it reduces complexity also.It helps in code reuse and helps to detect error easily.
It promotes sound programming practices and increases efficiency of the programmers.

Here we will mention our standard coding style rules:

1. Use camelCase when writing source code like function name or variable name.

2.A fully qualified class name has the following form:

 \<NamespaceName>(\<SubNamespaceNames>)*\<ClassName>

     a} A fully-qualified namespace and class must have the following structure \<Vendor Name>\(<Namespace>\)*<Class Name>

     b} Each namespace must have a "Vendor Name" namespace.

     c} Each namespace may have as many sub-namespaces as it needs.

3. The class namespace declaration must be on the same line as 'php'.

4. A class' opening { will be on the following line as under the class name.

5. Functions and control structures must use Allman style braces.

For example:

while (x == y)

{
    something();

    somethingelse();

}

6. Indent with tabs, align with spaces.

7. No multi line whitespace around double arrow.

8.   No multi line_whitespace before semicolons 

9. Ordered class elements should be applied.

10. Single space after semicolon. 

11. Custom or Package configuration filename must be in snake_case

config/my_configuration.php

12. Model names must be in singular form with its first letter in uppercase.

For example

class Mobile extends Model

{

...

13.Table names MUST be in plural form and MUST be all lower-case

14.Pivot table names MUST be in singular model names in alphabetical order

15.
