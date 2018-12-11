# Functional Requirements

## Glossary

| Name | Description |
| ---- | ----------- |
| Bitcoin_Message | The message displayed when the user selects the Payment_Type of Bitcoin. "If you selected the Bitcoin option we'll take you to the Coinbase site to set up your billing information. Due to the nature of exchanging Bitcoin, all Bitcoin transactions will be final." |
| Bitcoin_Type | A Payment_Type. |
| Credit_Card_Error | The Validation_Error returned when the user enters the Credit_Card_Number that doesn't meet the validation requirements. "Credit card numbers are between 13 and 19 digits." |
| Credit_Card_Input | The input field that collects Credit_Card_Numbers. Appears when the Credit_Card_Type is selected. | 
| Credit_Card_Number | A Payment_Type consisting of 13 to 19 numeric characters. |
| Credit_Card_Type | A Payment_Type. Requires entry of the Credit_Card_Number, Zip_Code, and CVV_Code. | 
| CVV_Code | The 3-digit verification code displayed on credit cards. Required for Credit_Card_Type payments. |
| CVV_Code_Input | The input field that collects the 3-digit numeric code corresponding to the Credit_Card_Type. |
| CVV_Code_Error | The Validation_Error returned when the user enters the CVV_Code that doesn't meet the validation requirements. "CVV code must be three-digits." |
| Email_Address | The user's email address. Must be in the format XXXX@XXXXXX.XXX |
| Email_Address_Input | The input field that collects the user's email address. |
| Email_Error | The Validation_Error returned when the user enters the Email_Address that doesn't meet the validation requirements. "CVV code must be three-digits." |
| Registration_Form | The system that collects the user's information. | 
| Name | The user's name. |
| Name_Input | The input field that collects the Name. |
| No_Credit_Card_Error | The Validation_Error returned when the user fails to enter the Credit_Card_Number in the Credit_Card_Input. "You must submit payment." |
| No_CVV_Code_Error | The Validation_Error returned when the user fails to enter the Name in the Name_Input. "You must provide the 3-digit CVV code on the back of your credit card." |
| No_Email_Error | The Validation_Error returned when the user fails to enter the Name in the Name_Input. "You must provide your email." |
| No_Name_Error | The Validation_Error returned when the user fails to enter the Name in the Name_Input. "You must provide your name." |
| No_Workshop_Error | The Validation_Error returned when the user fails to enter the Name in the Name_Input. "You must select at least one activity." | 
| No_Zip_Code_Error | The Validation_Error returned when the user fails to enter the Name in the Name_Input. "You must provide your credit card billing zip code." |
| Other_Role | The "Other" option in the job role section. |
| Other_Roles_Input | The input field that collects a user-defined role. |
| Payment_Type | The user option that determines which type of payment will be provided for the registration. |
| PayPal_Message | The message displayed when the user selects the Payment_Type of Bitcoin. "If you selected the PayPal option we'll take you to Paypal's site to set up your billing information, when you click “Register” below."|
| PayPal_Type | A Payment_Type. |
| Shirt_Style | The input field that collects the design of the t-shirt they user desires. |
| Shirt_Color | The input field that collects the color of the t-shirt they user desires. The available options depend on the selected Shirt_Style. |
| Success_Message | The notification informing the user that their Registration_Form has successfully processed. | 
| Total_Cost | The payment amount required for all selected Workshops. Totals the Workshop_Cost of each selected Workshop. |
| Validation_Error | An error returned to the user when required input doesn't match expected values, or is not present. |
| Validation_Tests | A logical test that compares entry to the known standard of acceptability. |
| Workshop | An activity that the user can register for. Each workshop has a Workshop_Cost. |
| Workshop_Cost | The cost of an individual Workshop. |
| Zip_Code | The 5-digit numeric code corresponding to the billing address of the Credit_Card_Number. Required for Credit_Card_Type payments. |
| Zip_Code_Input | The input field that collects the Zip_Code. |
| Zip_Code_Error | The Validation_Error returned when the user enters the CVV_Code that doesn't meet the validation requirements. "Zip code must be five-digits." |

## Priority 1

### Focus on Name Field
1. The Registration_Form shall focus on the Name_Input at page load.

### Other Job Roles
2. The Registration_Form shall allow the user to enter Other_Roles into the Registration_Form. Must use ID of "other-title". Must use placeholder of "Your Job Role".
3. When the user selects the Other option in Job_Roles, the Registration_Form shall display the Other_Roles_Input.
4. When JavaScript is disabled, the Registration_Form shall show the Other_Roles_Input at page load.

### Shirt Selection

5. When the Shirt_Style is "Theme - JS Puns", the Registration_Form shall allow the user to select from the following Shirt_Colors: Cornflower Blue, Dark Slate Grey, Gold.
6. When the Shirt_Style is "Theme - JS Puns", the Registration_Form shall allow the user to select from the following Shirt_Colors: Tomato, Steel Blue, Dim Grey.
7. The Registration_Form shall only display valid combinations of Shirt_Style and Shirt_Color.

### Workshops

8. When the user selects the Workshop, the Registration_Form shall disable selection for all Workshops that share the same Time as the selected Workshop.
9. When the user deselects the Workshop, the Registration_Form shall enable selection for all Workshops that share the same Time as the deselected Workshop.
10. When the user selects a Workshop, the Registration_Form shall add the Workshop_Cost to the Total_Cost.
11. The Registration_Form shall display the Total_Cost for the Workshops.

### Payments

12. The Registration_Form shall default the Payment_Type to the Credit_Card_Type.
13. The Registration_Form shall require the user to select one of the following Payment_Types: Credit Card, PayPal, Bitcoin.
14. When the user selects the Credit_Card_Type, the Registration_Form shall display the Credit_Card_Input.
15. When the user selects the PayPal_Type, the Registration_Form shall display the PayPal_Message.
16. When the user selects the Bitcoin_Type, the Registration_Form shall display the Bitcoin_Message.
17. When the user selects the Payment_Type, the Registration_Form shall hide all other Payment_Inputs.

### Validation

18. The Registration_Form shall ensure the user enters the Name.
19. The Registration_Form shall ensure the user enters the Email_Address.
20. The Registration_Form shall ensure that the user selects one or more Workshop.
21. When the user pays via Credit_Card_Type, the Registration_Form shall ensure the user enters a valid Credit_Card_Number.
22. When the user pays via Credit_Card_Type, the Registration_Form shall ensure the user enters the Zip_Code.
23. When the user pays via Credit_Card_Type, the Registration_Form shall ensure the user enters the CVV_Code.
24. When the user enters an invalid Name, the Registration_Form shall return the Name_Error to the user.
25. When the user enters an invalid Email_Address, the Registration_Form shall return the Email_Error to the user.
26. When the user fails to select one or more Workshops, the Registration_Form shall return the No_Workshop_Error to the user.
27. When the user enters an invalid Credit_Card_Number, the Registration_Form shall return the Credit_Card_Error to the user.
28. When the user enters an invalid Zip_Code, the Registration_Form shall return the Zip_Code_Error to the user.
29. When the user enters an invalid CVV_Code, the Registration_Form shall return the CVV_Code_Error to the user.

### Submission

30. The Registration_Form shall not allow submission unless the Name_Input isn't blank, the Email_Input passes Validation_Tests, one or more Workshops are selected, and the Payment_Type passes Validation_Tests.
31. When the user successfully submits the Registration_Form, the Registration_Form shall reset all entry selections.

## Priority 2

32. When the user selects the Shirt_Style, the Registration_Form shall display the Shirt_Color input.
33. The Registration_System shall return the Validation_Error in real-time.
34. When the user fails to enter the Email_Address, the Registration_Form shall return the No_Email_Error to the user.
35. When {the user selects the Credit_Card_Type for Payment_Type} AND {the user fails to enter the Credit_Card_Number}, the Registration_Form shall return the No_Credit_Card_Error to the user.
36. When the user fails to enter the Zip_Code, the Registration_Form shall return the No_Zip_Code_Error to the user.
37. When the user fails to enter the CVV_Code, the Registration_Form shall return the No_CVV_Code_Error to the user.
38. When the user successfully submits the Registration_Form, the Registration_Form shall display a Success_Message. 

# Constraints

1. The Registration_Form must work without JavaScript enabled.
2. The Registration_Form must use jQuery for functionality enhancements.
3. The Registration_Form must use JavaScript for validation and visual enhancements. Limited editing of the HTML.
4. The Visual_Design must remain consistent with the delivered documents.