* To check environment variables on build.gradle.kts:

` 
... buildscript {`

    val kotlinVersion = "1.3.71"
    val springBootVersion = "2.2.4.RELEASE"
    println("this is executed during the initialization phase.")
    println(System.getenv().forEach { t, u -> println("${t} ${u}") })...

