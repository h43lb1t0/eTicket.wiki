# Setup
### Step 1

Before anything else happens, an account must be created with the ticket provider [eveeno](https://eveeno.com).
 After you have registered, you need to set up your event. Follow my instructions here => [How to setup Eveeno](Setup-Eveeno)

### Step 2

Open the folder where the Python code is located and open "[config.json](https://github.com/h43lb1t0/eTicket/blob/main/config.json)" with a text editor of your choice.

`"Email" : "@gmail.com"` Here you have to enter your email address to which the tickets from Eveeno should be sent. you have to use an email account with an empty inbox. The best is to use a gmail account. (others have not been tested yet)

`"event" : "event",` replace the second "event" with the name of your event.

`"eventNo" : "1234",` here you enter the number you copied from the URL earlier.

`"ammount" : 100,` set the ammount of Tickets you want to order

`"minRan" : 10,`
`"maxRan" : 300,` don't change these two unless you read the technical wiki

`"cordsY" : 670,`
`"cordsX" : 310,` Here you determine the coordinates at which the QR code will be placed on the ticket. The X-axis runs from left to right and the Y-axis from bottom to top. To find out the exact coordinates it is best to experiment a bit. It is best to set the number of ticks to be ordered to 1.

`"template" : "template.pdf"` To use your own ticket design create a pdf file with your own name and enter it here, or call it "template.pdf".

### Step 3

If you don't have Python installed on your system yet, you can find instructions [here](https://realpython.com/installing-python/). It is best to use version 3.8.5, but at least 3.5. Under certain circumstances, 3.9.X may cause problems.
Now open a terminal (cmd at Windows) and type `pip3 install -r requirements.txt` to install all the necessary libraries.

# Run

You are ready to run the program by typing `python3 main.py` into the terminal.
The terminal will tell you everything else you need to know.

# How to validate tickets

The people who validate the tickets need a qr code scanner app on their smartphone. Preferably one that supports the automatic closing of websites. It is important to log in to Eveeno.com in the browser on the smartphone.

Once you have scanned the QR code, a website will open where you will see a big green button. It says "Entwerten" on it. If you can't see this, you are not logged in.