# Code Plan

## Functionality

* When the Page Loads:
  * Hide the following DOM elements:
    * Shirt_Color
    * Other_Role_Input
    * Bitcoin_Message
    * Credit_Card_Input
    * Zip_Code_Input
    * CVV_Code_Input
    * PayPal_Message
  * Remove the `pattern` attribute from the following fields:
    * Email_Input
    * Credit_Card_Input
    * Zip_Code_Input
    * CVV_Code_Input
  * Remove the `required` attribute from the following fields:
    * Name_Input
    * Email_Input
    * Workshop
  * Set up event listeners on the following fields:
    * Name_Input
    * Email_Input
    * Job_Role
    * Shirt_Style
    * Workshop
    * Payment_Type
    * Register button
* When the user `blur`s out of the Name_Input:
  * Check if the Name is blank. If so, return the No_Name_Error.
* When the user `blur`s the Email_Input:
  * Check if the Email_Address is blank. If so, return the No_Email_Error.
* When the user `change`s the Email_Input:
  * Check if the Email_Address meets the validation requirements: /\w+@\w+\.\w+/i
* When the user `change`s the Job_Role:
  * Check if the Job_Role is "Other_Role". If so, display the Other_Role_Input.
* When the user `change`s the Shirt_Style:
  * Remove the "Select Theme" option
  * Display the Shirt_Color corresponding to the selected Shirt_Style.
* When the user `change`s the Workshop:
  * Check if the selected Workshop conflicts with other options. If so, disable the other options.
  * Check if any disabled options need to be re-enabled. If so, re-enable them.
  * Add the Workshop_Cost to the Total_Cost.
  * Display the Total_Cost.
* When the user `change`s the Payment_Type:
  * Remove the "Select Payment Type" option.
  * If the Payment_Type is Credit_Card_Type:
    * Display the Credit_Card_Input, Zip_Code_Input, and CVV_Code_Input.
    * Set up event listeners on all three of the above inputs.
    * If the Bitcoin_Message or PayPal_Message are displayed, hide them. 
  * If the Payment_Type is PayPal_Type:
    * Display the PayPal_Message.
    * If the Credit_Card_Input, Zip_Code_Input, and CVV_Code_Input are displayed, disable their event listeners.
    * If the Bitcoin_Message or Credit_Card_Input, Zip_Code_Input, and CVV_Code_Input are displayed, hide them. 
  * If the Payment_Type is Bitcoin_Type:
    * Display the Bitcoin_Message.
    * If the Credit_Card_Input, Zip_Code_Input, and CVV_Code_Input are displayed, disable their event listeners.
    * If the PayPal_Message or Credit_Card_Input, Zip_Code_Input, and CVV_Code_Input are displayed, hide them.
* When the Payment_Type is Credit_Card_Type and the user `blur`s the Credit_Card_Input, the Zip_Code_Input, or the CVV_Code_Input:
  * Check if the field is blank. If so, return the No_[fieldName]_Error.
* When the Payment_Type is Credit_Card_Type and the user `change`s the Credit_Card_Input, the Zip_Code_Input, or the CVV_Code_Input:
  * Check if the field matches the expected input. If not, return the [fieldName]_Error.
* When the user `submit`s the Registration_Form:
  * Validate the following fields:
    * Name_Input !== blank
    * Email_Input matches regex
    * Workshop !== blank
    * Shirt_Style !== blank
    * Payment_Type !== blank
    * If Credit_Card_Type:
      * Credit_Card_Number !== blank
      * Credit_Card_Number matches regex
      * Zip_Code !== blank
      * Zip_Code matches regex
      * CVV_Code !== blank
      * CVV_Code matches regex

## Method Plan
### Methods
```js
onPageLoad()
  // hide fields
  // set up event listeners
  // disable HTML-only validation and patterns

onFieldChange(field)
  // process validation rules for field
  // return validation boolean

onFieldBlur(field)
  // check for blank
  // return boolean

onFormSubmit()
  // validate all fields
  // display success message
  // reset form

testBlank(val)
  // return val === '';

testRegex(val, regex)
  // return val.test(regex);

returnError(field, message)
  // create error element
  // append to the DOM as display: none
  // unhide on the field

```

### Regex Patterns
* Name_Input: `/\w+/i`
* Email_Input: `/[^@]+@[^@]+\.\w+/i`
* Credit_Card_Input: `/\d{13,19}/`
* Zip_Code_Input: `/\d{5}/`
* CVV_Code_Input: `/\d{3}/`