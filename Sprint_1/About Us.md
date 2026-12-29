# **About Us**



## **About Us GUI**

<p align="center">
<img src="https://github.com/user-attachments/assets/ecdce8ec-2151-4dde-9a27-bd287608bffe" alt="image" width="412" height="892">
</p>



## **About Us Screenshot**

<p align="center">
<img src="https://github.com/user-attachments/assets/da42eb7c-d817-42da-b4c8-a547f0b81b19"  alt="image" width="421" height="852">
</p>



The About Us screen provides information about the MyCart application. It is accessible from the Login screen and includes a button to return to the Login screen.



## **Features**
- Displays application description
- Lists key features of MyCart
- Login button to return to the Login screen

## **Source Code**

```kotlin
@Composable
fun AboutUsScreen(
    onContinue: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(all = 24.dp),
        verticalArrangement = Arrangement.SpaceBetween
    ) {
        Column {
            Text(
                text = "About Us",
                style = MaterialTheme.typography.headlineMedium,
                fontWeight = FontWeight.Bold
            )
            Spacer(modifier = Modifier.height(height = 16.dp))
            Text(
                text = "MyCart helps you discover products, save favorites, and check out in a few taps. Browse by category or search."
            )
            Spacer(modifier = Modifier.height(height = 16.dp))
            Text(text = "Features", fontWeight = FontWeight.Bold)
            Spacer(modifier = Modifier.height(height = 8.dp))
            Text(text = "• Browse and search products")
            Text(text = "• Save items to Favorites")
            Text(text = "• AI Advisor recommendations")
            Text(text = "• Fast cart and secure checkout")
        }

        Button(
            onClick = onContinue,
            modifier = Modifier.fillMaxWidth()
        ) {
            Text(text = "Login")
        }
    }
}
```



## **More Source Code**
https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Source%20Code/about%20us_code.png



## **Use Case Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/268459dc-f2b9-42d5-9472-354fefb54174" alt="image" width="1511" height="881"  >
</p>

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/1%20Use%20Case.drawio.png



## **Login Sequence Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/bbb8225f-fa0e-43af-be3e-79e9a9e71669" alt="image" width="1511" height="881">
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


