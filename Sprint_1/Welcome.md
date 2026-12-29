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



## **Use Case Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/268459dc-f2b9-42d5-9472-354fefb54174" alt="image" width="1511" height="881"  >
</p>

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/1%20Use%20Case.drawio.png



## **Login Sequence Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/1e369566-8342-47c8-837f-684b53377a8b" alt="image" width="1144" height="793">
</p>

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/2%20Login%20Sequence.drawio.png



## **Hierarchical Task Analysis (HTA) Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/bc9731c8-b6d3-487d-827d-148732d7a709" alt="image" width="1366" height="590">
</p>   

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/3%20HTA.drawio.png



## **Finite State Machine (FSM) Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/763287ed-44bf-4ad3-826b-61020f2f3530" alt="image" width="1774" height="1032">
</p>   

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/4%20FSM.drawio.png



## **Data flow (DFD) and Control Flow Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/bbee2cc9-25d5-4469-b638-717ce160ff16" alt="image" width="1512" height="872">
</p>   

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/5%20DFD%2B6%20Control%20Flow.drawio.png


