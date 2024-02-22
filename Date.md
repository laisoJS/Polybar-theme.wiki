# Date module
- **Type :** internal
- **Description :** The Date module in Polybar is designed to display the current time with customizable formats.
- **How to modify :**
   - For further customization, go check the [Polybar wiki on the date module](https://github.com/polybar/polybar/wiki/Module:-date)
   - If you want to change the format to MM/DD/YYYY replace the following line:
     ```ini
     date-alt = %H:%M:%S | %d-%m-%Y
     ```
     with
     ```ini
     date-alt = %H:%M:%S | %m-%d-%Y
     ```