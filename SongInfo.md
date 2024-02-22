# Song info module

- **Type :** custom/script

- **Description :** Displays information about the currently playing song, including the artist and title.

- **How to modify :**
    - Change the `exec = ` line with the info you want to show.\
      For Example, adding the album :
      ```ini
      exec = playerctl metadata --format "{{ artist }} - {{ album }} - {{ title }}"
      ```
    - If you want to add more info about the song, go check the [playerctl wiki](https://github.com/altdesktop/playerctl?tab=readme-ov-file#printing-properties-and-metadata)