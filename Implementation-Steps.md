### **Step 1:   Add Dependency**

Add this in root build.gradle at the end of repositories:

allprojects {
> 
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}

Add it to your project:

**implementation 'com.github.avishekmca:T19Device:1.1'**

![](https://github.com/avishekmca/T19Device/blob/main/wiki_img/img_1.PNG)

### **Step 2:     Register Services**

Add Services to manifiest file.

![](https://github.com/avishekmca/T19Device/blob/main/wiki_img/img_2.PNG)

### **Step 3:     Permissions**

For BBX T19 library to work in your application, you should add the following permissions to your AndroidManifest.xml:

![](https://github.com/avishekmca/T19Device/blob/main/wiki_img/img_3.PNG)




