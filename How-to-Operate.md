# Running the Demo
1. In the document browser, click on "send.py" found in "documents/rpi-fb-matrix". The code will then be pulled up in a program called Thonny. 
2. Hit the green play button.
3. Open up a new terminal shell
4. Type "cd Documents/rpi-fb-matrix"
5. Type "sudo ./display-test matrix.cfg"
6. Hit "control + c" to exit
7. If the infinity well is still on, type "python send.py 7"

# Create a new song for the equalizer
Tip: This is a tricky process and will take some time
1. Type "cava-master"
2. Type "./cava > filename.txt". 
3. Start playing the song. Cava tends to be extremely sensitive in the beginning, so to get consistent data, so after a minute or so of the music playing, pause for a couple seconds and then restart the song.
4. Once the song has ended, hit "control + c"
5. Open the text file that was just created.
6. Scroll down until you see all 1's (this is where you paused the music"
7. Delete all of the lines with only 1's and everything before it. Go to the end of the song and delete all of the lines with all 1's at the end. You now have a file that contains the data for the equalizer.
8. Move the text file into "Documents/rpi-fb-matrix"
9. Copy the code that was used to play Baba O'Riley 
10. Adjust the delays to get it to go with the song

# Editing matrix code
1. Change any file
2. In the terminal in the right folder path, type "make clean all"