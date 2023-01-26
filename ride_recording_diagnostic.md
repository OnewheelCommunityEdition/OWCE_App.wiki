# Ride Recording (diagnostic)
In its current form, ride recording is intended for diagnostic purposes. In future the data you record and stored on your phone will be able to be opened or exported within the app, submitted data will not.

The current goal of this system is to have a great way to show battery percentage based on cell/pack voltage, but there are a few complicated things that get in the way. This may already be a solved problem thanks to some members of the community and their contributions. In order to validate these contributions we need data from the community to confirm the result systems work correctly. 

The data that can be recorded and submitted can be analysed and re-played through the app with developer tools. From that we can look at the current voltage->battery% algorithm and if we see the battery% jumping around wildly we will know that this isn't correct.

And that is where you come in!

If you wish to record and submit a ride to the team you can do so with the following:
1. Connect to your board, do the app switch if you need to.
2. Press the blue hamburger icon in the top left.
3. Select `Record ride`, the app will now record a ride.
4. Ride around for a bit on your normal route, 1-5 minutes per recording should be plenty.
5. When you are happy with the data press the blue hamburger again and select `Stop recording ride`.
6. Now disconnect from your board to go back to the main menu.
7. Now press the blue hamburger for the final time and select `Past Rides`
8. From your recorded rides tap the one you wish to submit (you can also swipe to rename rides to keep track of what you did in that recording).
9. You will see our coming soon prompt, please select submit.
10. Fill in the additional info form as you see fit.
11. Hit submit. 🫡

NOTE 1: No location data is recorded into this diagnostic log.

NOTE 2: Personal identifiers (eg. board serial numbers) is removed by default.

NOTE 3: Selecting the `Allow publically` means the recording data may be published in the OWCE code repository itself allowing anyone with access to the code to replay that ride through the simulator. This is helpful when modifying the user interface.