# **Login**



## **Login GUI**

<p align="center">
<img src="https://github.com/user-attachments/assets/8710b9ca-0fc5-4485-ae91-ce10d81457aa" alt="image" width="412" height="892" >
</p>



## **Login Screenshot**



<p align="center">
<img src="https://github.com/user-attachments/assets/c7547507-6a32-4597-8ec2-40c353bc0c4b" alt="image" width="425" height="847" >
</p>

The Login feature allows registered users to sign in to the MyCart application using their email and password. It includes input validation, Remember Me functionality, and a maximum of 3 failed attempts before prompting a password reset.



## **Features**
- Email and Password input fields with validation
- Remember Me checkbox (saves email using PreferenceManager)
- Login button that authenticates with Firebase
- Failed attempt counter (maximum 3 attempts)
- Error messages displayed via Toast
- Navigation to Sign Up and About Us



## **Source Code (LoginScreen.kt)**
```kotlin
@Composable
fun LoginScreen(
    modifier: Modifier = Modifier,
    onSignUpClick: () -> Unit,
    onLoginClick: () -> Unit,
    onAboutUsClick: () -> Unit,
    viewModel: LoginViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()

    if (uiState.errorMessages.isNotEmpty()) {
        ShoppingShowToastMessage(message = uiState.errorMessages.first().asString())
        viewModel.consumedErrorMessage()
    }

    ShoppingScaffold(...) { paddingValues ->
        LoginScreenContent(
            emailValue = viewModel.email,
            passwordValue = viewModel.password,
            onEmailValueChange = viewModel::updateEmailField,
            onPasswordValueChange = viewModel::updatePasswordField,
            onLoginClicked = { viewModel.login(onNavigate = onLoginClick) },
            onForgotPasswordClick = { viewModel.showPasswordResetDialog() },
            onRegisterClick = onSignUpClick,
            onAboutUsClick = onAboutUsClick,
            checked = viewModel.rememberMe,
            onCheckedChange = viewModel::updateRememberMeBox,
            isLoading = uiState.isLoading
        )
    }
}
Source Code (LoginViewModel.kt)

fun login(onNavigate: () -> Unit) {
    // Validation using AuthFieldCheckers
    if (isEmailOk && isPasswordOk) {
        viewModelScope.launch(ioDispatcher) {
            _uiState.update { it.copy(isLoading = true) }
            firebaseRepository.login(Auth(email, password))
                .addOnCompleteListener { task ->
                    if (task.isSuccessful) {
                        if (rememberMe) {
                            preferenceManager.saveData(REMEMBER_ME, true)
                            preferenceManager.saveData("SAVED_EMAIL", email)
                        }
                        onNavigate()
                    } else {
                        failedAttempts++
                        if (failedAttempts >= MAX_ATTEMPTS) {
                            // Show password reset dialog
                        }
                    }
                }
        }
    }
}

``` 



### **More source codes**

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Source%20Code/Login_code.png
