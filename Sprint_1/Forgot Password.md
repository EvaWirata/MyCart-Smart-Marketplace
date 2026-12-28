# **Forgot Password**

The Forgot Password feature allows users who have forgotten their password to request a password reset email. When the user taps the "Forgot Password?" button on the Login screen, a dialog appears asking for their email address. The system then sends a reset email using Firebase Authentication.

### Features
- Forgot Password button on Login screen
- Dialog for entering email address
- Email validation
- Sends password reset email via Firebase
- Success Toast message after email is sent
- Error handling for invalid email

### Source Code (LoginViewModel.kt)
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

