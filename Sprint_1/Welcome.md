# **Welcome**

## **Welcome GUI**

<p align="center">
  <img src="https://github.com/user-attachments/assets/93bfc29e-804c-4cf5-830d-637c7873f2c0" alt="MyCart Logo" width="412" height="892">
</p>



## **Welcome Screenshot**

<p align="center">
<img src="https://github.com/user-attachments/assets/bf93ae21-8c1c-485c-b2c2-4248d7ddb82c" width="422" height="847" alt="image">
</p>




The Welcome is the first screen displayed when the user opens the MyCart application. It shows the application name and a loading indicator, then automatically navigates to the next screen after 5 seconds.

## **Features**
- Displays "MyCart" and "Welcome" text
- Shows a CircularProgressIndicator
- Automatically calls `onFinished()` after a 5-second delay using `LaunchedEffect`

## **Source Code**
```kotlin
package com.ahmetocak.shoppingapp.presentation.welcome

@Composable
fun WelcomeScreen(
    onFinished: () -> Unit
) {
    LaunchedEffect(key1 = Unit) {
        delay(timeMillis = 5000)
        onFinished()
    }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.White),
        contentAlignment = Alignment.Center
    ) {
        Column(
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {
            Text(
                text = "MyCart",
                style = MaterialTheme.typography.headlineLarge,
                fontWeight = FontWeight.Bold,
                color = Color.Black
            )
            Spacer(modifier = Modifier.height(height = 8.dp))
            Text(
                text = "Welcome",
                style = MaterialTheme.typography.titleMedium,
                color = Color.Gray
            )
            Spacer(modifier = Modifier.height(height = 24.dp))
            CircularProgressIndicator()
            Spacer(modifier = Modifier.height(height = 24.dp))
        }
    }
}

![Welcome Screen](Images/1%20Welcome_Screenshot.png)

```



### **More***

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Source%20Code/Welcome_code.png
https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Source%20Code/Welcome_code_2.png


