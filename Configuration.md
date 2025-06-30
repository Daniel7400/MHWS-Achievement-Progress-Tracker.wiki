This mod offers a wide array of options for customization so you can tailor the experience to what fits you best. Listed under the **Script Generated UI** in the REFramework window will be a section called **Achievement Progress Tracker**, which can be expanded to show the configuration options.

![image](https://github.com/user-attachments/assets/0287085b-339e-4360-9390-523b140ac6de)

***

### Overview

<table>
  <tr>
    <td width="40%">
        <img src="https://github.com/user-attachments/assets/a4847521-0653-4a92-9202-2dc793c3c71c" width="100%">
    </td>
    <td width="60%">
        &bull; <code>Reset Config</code> - A button at the very top of the mod menu, that can be pressed to reset all configuration values back to their default state. This cannot be un-done once pressed, and you will have to re-adjust any settings you want back.<br><br>&bull; <code>Enabled</code> - A checkbox, checked by default, that allows you toggle the functionality of the mod on and off. When un-checked the mod won't display any of the achievement trackers.<br><br>&bull; <code>Settings</code> - A broad section to contains the rest of the settings for particular aspects of the mod. Broken into three sections: <a href="#display-settings">Display</a>, <a href="#tracking-settings">Tracking</a>, <a href="#language-settings">Language</a>
    </td>
  </tr>
</table>

***

### Display Settings
A section dedicated to modifying various aspects about the notification.

<table>
  <tr>
    <td width="40%">
        <img src="https://github.com/user-attachments/assets/d70584ff-af7d-42e6-9291-32af29c6332d">
    </td>
    <td width="60%">
        &bull; <code>Size</code> - A dropdown list, set as "<strong>Medium</strong>" by default, that allows you to control the overall size of the achievement trackers on-screen.<br><br>&bull; <code>Alignment</code> - A table with button options, set as "<strong>Bottom Left</strong>" by default, that the starting alignment anchor of the achievement trackers on-screen. The selected option will have a <code>*</code> before the button.<br><br>&bull; <code>Adjust Position</code> - A pair of number sliders, set to 0 by default, that can be used to move where the notification is drawn on the screen. Changes to the X position move it left and right. Changes to the Y position move it up and down.<br><br>&bull; <code>Render Trackers Horizontally</code> - A checkbox, <strong>un-checked</strong> by default, that allows you switch the achievement trackers to render horizontally instead of vertically.<br><br>&bull; <code>Show Achievement Images</code> - A checkbox, <strong>checked</strong> by default, that allows you to show/hide the images that display in the achievement trackers.<br><br>&bull; <code>Display Progress as Percentage</code> - A checkbox, <strong>un-checked</strong> by default, that allows you to toggle between a percentage (<code>75%</code>) or a ratio (<code>75 / 100</code>) that to display the progress inside the achievement trackers.<br><br>&bull; <code>Center Align Tracker Text</code> - A checkbox, <strong>un-checked</strong> by default, that allows you to toggle whether the text in the achievement trackers are centered or not.<br><br>&bull; <code>Show In-Game Progress Notifications</code> - A checkbox, <strong>checked</strong> by default, that allows you to toggle whether the game will display in-game notifications when progress on an achievement tracker is made.<br><br>&bull; <code>Color</code> - A sub section that contains all color pickers (see below for more details).
    </td>
  </tr>
  <tr>
    <td width="40%">
        <img src="https://github.com/Daniel7400/MHR-Achievement-Progress-Tracker/assets/8680338/354305ac-fc3b-411f-adc4-5d8505ddf1fb" width="100%">
    </td>
    <td width="60%">
        &bull; <code>Box Background</code> - A color picker, set as <a href="https://www.colorhexa.com/0E141B">0xFF0E141B</a> by default, that can be used to adjust the color of background box that holds all of the achievement trackers. The current look of the color can be seen in the preview box labeled as <code>Current</code> to the right of the picker.<br><br>&bull; <code>Achievement Tracker Background</code> - A color picker, set as <a href="https://www.colorhexa.com/23262E">0xFF23262E</a> by default, that can be used to adjust the color of background for the achievement tracker itself. The current look of the color can be seen in the preview box labeled as <code>Current</code> to the right of the picker.<br><br>&bull; <code>Progress Bar Background</code> - A color picker, set as <a href="https://www.colorhexa.com/3D4450">0xFF3D4450</a> by default, that can be used to adjust the color of background for progress bar (only visible if it is not completed). The current look of the color can be seen in the preview box labeled as <code>Current</code> to the right of the picker.
    </td>
  </tr>
  <tr>
    <td width="40%">
        <img src="https://github.com/Daniel7400/MHR-Achievement-Progress-Tracker/assets/8680338/075b0a06-f721-4cc4-941e-35b1c52bc522" width="100%">
    </td>
    <td width="60%">
        &bull; <code>Progress Bar</code> - A color picker, set as <a href="https://www.colorhexa.com/1A9FFF">0xFF1A9FFF</a> by default, that can be used to adjust the color of progress bar that shows the progress. The current look of the color can be seen in the preview box labeled as <code>Current</code> to the right of the picker.<br><br>&bull; <code>Completed Progress Bar</code> - A color picker, set as <a href="https://www.colorhexa.com/9DC34C">0xFF9DC34C</a> by default, that can be used to adjust the color of completed progress bar. The current look of the color can be seen in the preview box labeled as <code>Current</code> to the right of the picker.<br><br>&bull; <code>Achievement Tracker Name Text</code> - A color picker, set as white by default, that can be used to adjust the color of the text that displays the name of the achievement. The current look of the color can be seen in the preview box labeled as <code>Current</code> to the right of the picker.
    </td>
  </tr>
  <tr>
    <td width="40%">
        <img src="https://github.com/Daniel7400/MHR-Achievement-Progress-Tracker/assets/8680338/d6589c6a-fcda-41ec-9e96-2150429fb647" width="100%">
    </td>
    <td width="60%">
        &bull; <code>Achievement Tracker Description Text</code> - A color picker, set as white by default, that can be used to adjust the color of the text that displays the description of the achievement. The current look of the color can be seen in the preview box labeled as <code>Current</code> to the right of the picker.<br><br>&bull; <code>Progress Bar Text</code> - A color picker, set as white by default, that can be used to adjust the color of the text that displays within the progress bar. The current look of the color can be seen in the preview box labeled as <code>Current</code> to the right of the picker.<br><br>&bull; <code>Completed Progress Bar Text</code> - A color picker, set as white by default, that can be used to adjust the color of the text that displays within the completed progress bar. The current look of the color can be seen in the preview box labeled as <code>Current</code> to the right of the picker.
    </td>
  </tr>
</table>

***

### Tracking Settings
A section dedicated to modifying various aspects about the warning notifications specifically.

<table>
  <tr>
    <td width="40%">
        <img src="https://github.com/user-attachments/assets/c156509e-2f1b-4275-9dfe-3d49a8fdaa4a" width="100%">
    </td>
    <td width="60%">
        &bull; <code>Show Completed Achievements</code> - A checkbox, checked by default, that controls whether completed achievements will be displayed or not. When un-checked, completed achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>A True Hunter Is Never Satisfied</code> - A checkbox, checked by default, that controls whether the <strong>A True Hunter Is Never Satisfied</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Hunters United Forever</code> - A checkbox, checked by default, that controls whether the <strong>Hunters United Forever</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Someone Worth Following</code> - A checkbox, checked by default, that controls whether the <strong>Someone Worth Following</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Capture Pro</code> - A checkbox, checked by default, that controls whether the <strong>Capture Pro</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Monster Slayer</code> - A checkbox, checked by default, that controls whether the <strong>Monster Slayer</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Seasoned Hunter</code> - A checkbox, checked by default, that controls whether the <strong>Seasoned Hunter</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Top of the Food Chain</code> - A checkbox, checked by default, that controls whether the <strong>Top of the Food Chain</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>East to West, A Hunter Never Rests</code> - A checkbox, checked by default, that controls whether the <strong>East to West, A Hunter Never Rests</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>A-fish-ionado</code> - A checkbox, checked by default, that controls whether the <strong>A-fish-ionado</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Campmaster</code> - A checkbox, checked by default, that controls whether the <strong>Campmaster</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Bourgeois Hunter</code> - A checkbox, checked by default, that controls whether the <strong>Bourgeois Hunter</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Gossip Hunter</code> - A checkbox, checked by default, that controls whether the <strong>Gossip Hunter</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Impregnable Defense</code> - A checkbox, checked by default, that controls whether the <strong>Impregnable Defense</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Power Is Everything</code> - A checkbox, checked by default, that controls whether the <strong>Power Is Everything</strong> achievement will be displayed or not. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Explorer of the Eastlands</code> - A checkbox, checked by default, that controls whether the <strong>Explorer of the Eastlands</strong> achievement will be displayed or not. When checked and <strong>NOT</strong> completed, this will have an expandable section that will list any missing entries you may have. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Monster Ph.D.</code> - A checkbox, checked by default, that controls whether the <strong>Monster Ph.D.</strong> achievement will be displayed or not. When checked and <strong>NOT</strong> completed, this will have an expandable section that will list any missing entries you may have. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Miniature Crown Collector</code> - A checkbox, checked by default, that controls whether the <strong>Miniature Crown Collector</strong> achievement will be displayed or not. When checked and <strong>NOT</strong> completed, this will have an expandable section that will list any missing entries you may have. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Miniature Crown Master</code> - A checkbox, checked by default, that controls whether the <strong>Miniature Crown Master</strong> achievement will be displayed or not. When checked and <strong>NOT</strong> completed, this will have an expandable section that will list any missing entries you may have. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Giant Crown Collector</code> - A checkbox, checked by default, that controls whether the <strong>Giant Crown Collector</strong> achievement will be displayed or not. When checked and <strong>NOT</strong> completed, this will have an expandable section that will list any missing entries you may have. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Giant Crown Master</code> - A checkbox, checked by default, that controls whether the <strong>Giant Crown Master</strong> achievement will be displayed or not. When checked and <strong>NOT</strong> completed, this will have an expandable section that will list any missing entries you may have. When un-checked, this achievements will be omitted from the trackers being displayed.<br><br>&bull; <code>Eastward Wings</code> - A checkbox, checked by default, that controls whether the <strong>Eastward Wings</strong> achievement will be displayed or not. When checked and <strong>NOT</strong> completed, this will have an expandable section that will list any missing entries you may have. When un-checked, this achievements will be omitted from the trackers being displayed.
    </td>
  </tr>
</table>

***

### Language Settings
A section that contains a dropdown list, with the built in en-US selected as default, that allows you to change the language used in the REFramework mod UI and the notifications. If you would like more information, go check out the [Language](Language) page.

![image](https://github.com/user-attachments/assets/e72662f4-6ac7-46ee-83a7-c9460d49852e)