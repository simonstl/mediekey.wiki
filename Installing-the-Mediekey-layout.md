To use Mediekey, you need:

* Windows
* A physical Canadian French keyboard like the HP SK806a or Dell KB216T CB36YV. (Sorry, Windows doesn't support this for on-screen keyboards.)
* The Microsoft Keyboard Layout Creator (MKLC), which itself requires the .NET runtime 2.09, and the Microsoft .NET Framework 2.0 Service Pack 1.
* Text or document editors that support Unicode. (Most contemporary ones do.)
* Fonts that support these characters. (Many fonts that come with Windows do, as do many 'pro' fonts available for purchase.)

# Compiling the layout in MKLC

Once you have MKLC installed, you can download the key file you need, [HpSK806a.klc](https://github.com/simonstl/mediekey/blob/master/HpSK806a.klc). 

When you start up MKLC, you'll see something like Figure 1.
[[images/01MKLC1-opening.png]]

Figure 1 - _MKLC displaying blank layout._

On the File menu, go to Load Source File... and something like Figure 2 will appear.  You will probably need to navigate to the HPSK806a.klc file you downloaded.

[[images/02MKLC2-loading.png]]

Figure 2 - _Open dialog in MKLC._

Once you've opened the HPSK806a.klc file, MKLC will show the keyboard layout.  It's not using any modifier keys, so Figure 3 shows everything is in lower case.

[[images/03MKLC3-loaded.png]]

Figure 3 - _MKLC shows off the keyboard layout._

If MKLC shows you roughly that set of characters but a different keyboard organization, go to the View menu and select Options....  That will bring up the dialog box in Figure 4. You should choose the middle option and then click OK to continue.

[[images/04MKLC4-layoutType.png]]

Figure 4 - _Setting MKLC to show the physical keyboard layout that matches these keyboards._

It's also a good (though optional) idea to look at the layout as it would be with the Shift and AltGr keys pressed. MKLC offers checkboxes along the left that tell it to do that.  Figures 5 and 6 show MKLC's rendering of the layout with the Shift key and then the AltGr key.


[[images/05MKLC5-shift.png]]

Figure 5 - _MKLC's interpretation of the Mediekey layout with the Shift key pressed._

[[images/06MKLC-AltGr.png]]

Figure 6 - _MKLC's interpretation of the Mediekey layout with the AltGr key pressed._

To compile the keyboard so you can install it in Windows, go to the Project > Build DLL and Setup Package menu item. MKLC will validate the layout, and show the dialog box in Figure 7.

[[images/07MKLC7-warnings.png]]

Figure 7 - _Warning dialog with option to visit log._

Mediekey very deliberately includes Unicode characters that go beyond the French(Canada) default system code page 1252, so there will always be warnings.  As it notes, "This may cause compatibility problems in non-Unicode applications."  However, if you're doing the kind of work Mediekey is built for, you likely are working in Unicode applications.  (Most recent editors support Unicode, though many older ones still don't.)

If you're just installing Mediekey, you don't need to see the log.  Click No, and and the next dialog box will tell you where MKLC put the installation files.  Figure 8 shows that it offers to open the directory, which you should probably do.

[[images/08MKLC8-directory.png]]

Figure 8 - _Do you want to open the directory?  Probably yes._

# Running the Installer

# Turning the Keyboard on in Settings

# Selecting the Keyboard