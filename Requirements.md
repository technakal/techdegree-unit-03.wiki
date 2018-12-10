# User Stories

1. As a User, I can start typing into the first field as soon as the page loads, so I don't have to manually click into the field.
2. As a User, I can enter a Job_Role other than the pre-defined options, so that my role can be represented.
3. As a user, I can only select valid combinations of t-shirts and Colors, so that I'm not disappointed when I get a t-shirt that differs from my expectations.


# Functional Requirements

## Glossary

## Priority 1

### Focus on Name Field
1. The Requirements_Form shall focus on the Name_Input at page load.

### Other Job Roles
2. The Requirements_Form shall allow the user to enter Other_Roles into the Requirements_Form.
  a. Must use ID of "other-title"
  b. Must use placeholder of "Your Job Role"
3. When the user selects the Other option in Job_Roles, the Requirements_Form shall display the Other_Roles_Input.
4. When JavaScript is disabled, the Requirements_Form shall show the Other_Roles_Input at page load.
5. When the Shirt_Style is "Theme - JS Puns", the Requirements_Form shall allow the user to select from the following Shirt_Colors:
  * Cornflower Blue
  * Dark Slate Grey
  * Gold
6. When the Shirt_Style is "Theme - JS Puns", the Requirements_Form shall allow the user to select from the following Shirt_Colors:
  * Tomato
  * Steel Blue
  * Dim Grey
7. The Requirements_Form shall only display valid combinations of Shirt_Style and Shirt_Color.
8. When the user selects the Workshop, the Requirements_Form shall disable selection for all Workshops that share the same Time as the selected Workshop.
9. When the user deselects the Workshop, the Requirements_Form shall enable selection for all Workshops that share the same Time as the deselected Workshop.
10. The Requirements_Form shall display the Total_Cost for the Workshops.
11. When the user selects a Workshop, the Requirements_Form shall add the Workshop_Cost to the Total_Cost.
12. The Requirements_Form shall require the user to select one of the following Payment_Types:
  * Credit Card
  * PayPal
  * Bitcoin
14. When the user selects the Credit_Card_Type, the Requirements_Form shall display the Credit_Card_Input.
15. When the user selects the PayPal_Type, the Requirements_Form shall display the PayPal_Input.
16. When the user selects the Bitcoin_Type, the Requirements_Form shall display the Bitcoin_Input.
17. When the user selects the Payment_Type, the Requirements_Form shall hide all other Payment_Inputs.
[TODO - Left off at Form validation]

## Priority 2

## Priority 3

# Constraints

1. The Registration_Form must work without JavaScript enabled.
2. The Registration_Form must use jQuery for functionality enhancements.
3. The Registration_Form must use JavaScript for validation and visual enhancements. Limited editing of the HTML.
4. The Visual_Design must remain consistent with the delivered documents.