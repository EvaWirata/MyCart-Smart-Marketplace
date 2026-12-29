# **Forgot Password**

## **Forgot Password GUI**

<p align="center">
<img src="https://github.com/user-attachments/assets/f610df5b-78b4-42e9-a8bb-7ab508351cca" alt="image" width="412" height="892">
</p>



## **Forgot Password Screenshot**

<p align="center">
<img src="https://github.com/user-attachments/assets/94256330-63d6-4587-bbc7-166ac9057b5d" alt="image" width="422" height="837">
</p>



The Forgot Password feature allows users who have forgotten their password to request a password reset email. When the user taps the "Forgot Password?" button on the Login screen, a dialog appears asking for their email address. The system then sends a reset email using Firebase Authentication.



## **Features**
- Forgot Password button on Login screen
- Dialog for entering email address
- Email validation
- Sends password reset email via Firebase
- Success Toast message after email is sent
- Error handling for invalid email



## **Source Code (LoginViewModel.kt)**
```kotlin
fun showPasswordResetDialog() {
    _uiState.update { it.copy(showPasswordResetDialog = true) }
}

fun sendPasswordResetEmail() {
    val isPasswordResetEmailOk = AuthFieldCheckers.checkEmailField(
        email = passwordResetEmail,
        onBlank = {
            _uiState.update { it.copy(resetPasswordEmailFieldErrorMessage = "Please fill in this field") }
        },
        onUnValid = {
            _uiState.update { it.copy(resetPasswordEmailFieldErrorMessage = "Please enter a valid email") }
        },
        onCheckSuccess = {
            _uiState.update { it.copy(resetPasswordEmailFieldErrorMessage = null) }
        }
    )

    if (isPasswordResetEmailOk) {
        viewModelScope.launch(ioDispatcher) {
            _uiState.update { it.copy(isLoading = true) }
            firebaseRepository.sendResetPasswordEmail(passwordResetEmail)
                .addOnCompleteListener { task ->
                    if (task.isSuccessful) {
                        _uiState.update { it.copy(isLoading = false, isResetPasswordMailSend = true) }
                    } else {
                        _uiState.update {
                            it.copy(
                                isLoading = false,
                                errorMessages = listOf(
                                    task.exception?.message?.let { UiText.DynamicString(it) }
                                        ?: UiText.StringResource(R.string.something_went_wrong)
                                )
                            )
                        }
                    }
                }
        }
    }
}

fun consumedResetPasswordState() {
    passwordResetEmail = ""
    _uiState.update { it.copy(showPasswordResetDialog = false, isResetPasswordMailSend = false) }
}

Source Code (LoginScreen.kt - Dialog)

if (uiState.showPasswordResetDialog) {
    Dialog(onDismissRequest = viewModel::consumedResetPasswordState) {
        Card(...) {
            Column(...) {
                AuthEnterEmailOtf(
                    value = viewModel.passwordResetEmail,
                    onValueChange = viewModel::updatePasswordResetEmail,
                    isError = uiState.resetPasswordEmailFieldErrorMessage != null,
                    labelText = ...
                )
                ShoppingButton(
                    onClick = viewModel::sendPasswordResetEmail,
                    buttonText = stringResource(id = R.string.send)
                )
            }
        }
    }
}
```



### **More Source Codes**
https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Source%20Code/Login_code_view3.png



## **Use Case Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/268459dc-f2b9-42d5-9472-354fefb54174" alt="image" width="1511" height="881"  >
</p>

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/1%20Use%20Case.drawio.png



## **Forgot Password Sequence Diagram**



<p align="center">
<img src="https://github.com/user-attachments/assets/9a25e758-2f94-47b9-9c3a-8735cb494585" alt="image" width="1082" height="753"  >
</p>

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/2%20ForgotPassword%20Sequence.drawio.png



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
