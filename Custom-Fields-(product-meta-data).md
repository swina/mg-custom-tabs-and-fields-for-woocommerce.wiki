Create a custom field is quite simple. From the Admin menu select Moodgiver Custom Tabs & Fields > Custom Fields to access the custom fields admin screen.

![](https://github.com/swina/mg-custom-tabs-and-fields-for-woocommerce/blob/master/assets/screenshot-4.png)

### Custom Fields section 
You will have list of all defined custom fields (list will be empty after first activation) with:
* **Field label**: label of the field displayed in the frontend
* **Enabled**: display custom field or not
* **Description Tab**: custom field will be queued to the description tab of the product page
    (_If you assign a custom field to the default description tab and to custom tab they will be displayed in both tabs_)
* **Custom Tab**: custom tab assigned to the custom field (_assignment is done thru custom tabs manager_)
* **Product Page Meta**: field will be queue to the product meta section
* **Trash Icon**: delete custom fields
* **Bars Icon**: you can drag and drop to set the output order of the custom field (_just drag the row to set your custom order output of the custom fields_)

### Custom Fields Layout settings
This options sets the layout setting of the custom fields output in the front page.
* **Table**: Custom fields will be displayed in a table format with 1 column for the custom field label and 1 column for data (css class is `mood_custom_fields_table`)
* **Paragraph**: Custom fields will be displayed as paragraph with heading for the label and normal text (css class is `mood_custom_fields_wrap`)

