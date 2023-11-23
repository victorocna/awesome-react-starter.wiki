## Introduction

Forms are the main way any user inputs data in any front-end app. This makes forms one of the most important components of any front-end app.

Every form must implement at least:

* validation of user data
* state management for user data
* submit logic

## Single step complex forms

A complex form is defined as a form which has many types of elements such as input, textarea, dropdown, combobox, file upload and other elements.

The best approach for this type of form is to send everything at once to the back-end, including the files, from the form state.

Until the user successfully submits a form, no data should be stored in the back-end. Data should be transient until that stage. Users should be prompted with an alert if they are trying to navigate away from the form and the form data is not yet saved.

## Multi step complex forms

For multi step forms you can use the same page for all form steps and navigate between them without leaving the page instead of having multiple pages. This way you simplify the form since you do not need to save the form state between pages.

## Not recommended

These approaches are not recommended since they complicate the form logic without any real benefits:

* any logic that saves data before the form is submitted by the user (e.g.: drafts)
* any logic that stores data between pages (e.g.: local storage, cookies)
