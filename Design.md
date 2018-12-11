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
* When the user `blurs` out of the Name_Input:
  * Check if the Name is blank. If so, return the No_Name error.
* When the user `changes` the Email_Input:
  * Check if the Email_Address is blank. If so, return the No_Email_Address error.

## Method Plan

# Visual Design

## Fonts

## Colors

## Elements

## Mockups