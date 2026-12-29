# **Sign Up**



## **Sign Up GUI**

<p align="center">
<img src="https://github.com/user-attachments/assets/f1f18cac-9c14-43c6-ad7e-5fa285708290" alt="image" width="412" height="892" >
</p>



## **Sign Up Screenshot**

<p align="center">
<img src="https://github.com/user-attachments/assets/e6017eb4-46ce-4037-845c-158afd780df4" alt="image" width="422" height="847">
</p>



The Sign Up feature allows new users to create an account. It validates the email, password, and confirm password fields before creating the account with Firebase Authentication.

## **Features**
- Email, Password, and Confirm Password fields
- Validation for empty fields, email format, password length, and password matching
- Firebase account creation
- Email verification
- Loading state and error messages

## **Source Code (SignUpViewModel.kt)**
```kotlin
@HiltViewModel
class SignUpViewModel @Inject constructor(
    private val firebaseRepository: FirebaseRepository,
    private val ioDispatcher: CoroutineDispatcher
) : ViewModel() {

    private val _uiState = MutableStateFlow(SignUpUiState())
    val uiState: StateFlow<SignUpUiState> = _uiState.asStateFlow()

    var email by mutableStateOf("")
        private set
    var password by mutableStateOf("")
        private set
    var verifyPassword by mutableStateOf("")
        private set

    fun signUp(onNavigate: () -> Unit) {
        val isEmailOk = AuthFieldCheckers.checkEmailField(...)
        val isPasswordOk = AuthFieldCheckers.checkPassword(...)
        val isVerifyPasswordOk = checkVerifyPasswordField()

        if (isEmailOk && isPasswordOk && isVerifyPasswordOk) {
            viewModelScope.launch(ioDispatcher) {
                _uiState.update { it.copy(isLoading = true) }
                firebaseRepository.createAccount(Auth(email, password))
                    .addOnCompleteListener { signUpTask ->
                        if (signUpTask.isSuccessful) {
                            firebaseRepository.sendEmailVerification()
                                .addOnCompleteListener { verificationTask ->
                                    if (verificationTask.isSuccessful) onNavigate()
                                }
                        } else {
                            // Handle error
                        }
                    }
            }
        }
    }

    private fun checkVerifyPasswordField(): Boolean {
        return if (verifyPassword.isBlank()) {
            _uiState.update { it.copy(verifyPasFieldErrorMessage = UiText.StringResource(R.string.please_fill_in_this_field)) }
            false
        } else if (verifyPassword != password) {
            _uiState.update { it.copy(verifyPasFieldErrorMessage = UiText.StringResource(R.string.passwords_do_not_match)) }
            false
        } else {
            _uiState.update { it.copy(verifyPasFieldErrorMessage = null) }
            true
        }
    }

    fun consumedErrorMessage() {
        _uiState.update { it.copy(errorMessages = listOf()) }
    }
}

data class SignUpUiState(
    val isLoading: Boolean = false,
    val errorMessages: List<UiText> = listOf(),
    val isSignUpEnd: Boolean = false,
    val emailFieldErrorMessage: UiText? = null,
    val passwordFieldErrorMessage: UiText? = null,
    val verifyPasFieldErrorMessage: UiText? = null
)
```


### **More Source Codes**

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Source%20Code/Sign%20Up.png



## **Use Case Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/268459dc-f2b9-42d5-9472-354fefb54174" alt="image" width="1511" height="881"  >
</p>

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/1%20Use%20Case.drawio.png



## **Sign Up Sequence Diagram**

<p align="center">
<img src="https://github.com/user-attachments/assets/ba88c068-cb25-4f73-bd59-3d14388fa91d" alt="image" width="1124" height="796">
</p>

https://github.com/EvaWirata/MyCart-Smart-Marketplace/blob/main/Sprint_1/Images/2%20SignUp.drawio.png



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

