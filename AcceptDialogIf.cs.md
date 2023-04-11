## AcceptDialogIf(List<string> dialogTexts) Method

Accepts the current dialog if it contains any of the specified dialog texts.

### Parameters
- `dialogTexts` : A list of strings representing the texts to search for in the dialog message.

### Returns
- A boolean value indicating whether a dialog was accepted. Returns `true` if a dialog was accepted, `false` otherwise.

### Remarks
This method checks if a dialog is currently present, and if its message contains any of the specified dialog texts. If a dialog is present and its message contains any of the specified dialog texts, it logs an information message with the message of the dialog, accepts the dialog, and returns `true`. If no dialog is present, or if its message does not contain any of the specified dialog texts, it returns `false`.
