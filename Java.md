# Introduction #

Add your content here.


# Details #

# Nested Classes #

Non-static nested classes 可以访问外部class的任意成员，而static的不能。

http://docs.oracle.com/javase/tutorial/java/javaOO/nested.html

#JNI->java
## Using javap to Generate Method Signatures
To eliminate the mistakes in deriving method signatures by hand, you can use the javap tool to print out method signatures. For example, by running:
`javap -s -p bin/classes/com/idsee/ar/activity/HomeActivity.class`