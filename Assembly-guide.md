# Preparation
For the assembly you need to print all printable parts as described in Printing instructions and the electronic parts described in BOM.
# Electronic
We are going to start with electronic part of Blobster. You can see the main parts necessary on the following picture. 

_While working on electronic I was printing the new version of Base (equipped with microSD card mount) so the Base color changes in further pictures._
![IMG_1407](https://user-images.githubusercontent.com/31905125/154853101-f305b00e-836d-4bc6-902b-348bb47105f6.JPEG)
Lets start with some cable preparation. From left to right: Display connector, microSD card reader and something what I call "servo cube" - it allows you to connect servo connectors (it's good idea to keep them for possible future change) and to save some complex wiring. It's simply thing built from small piece of breadboard which connects all servo's VCC and GND to just two wires and the another three wires are going to be connected to Arduino as described in wiring diagram.

_Please do not comment my soldering, I know how poor I'm in this area ;-)_
![IMG_1408](https://user-images.githubusercontent.com/31905125/154853103-d469c4c9-1519-4e5e-96ec-831dd31127f7.JPEG)
Connect everything together as described in wiring diagram. **Don't forget to dial your StepDown converter to 4.8 V on output!**

_I recommend to shorten you cables not too much as it is nightmare to assemble everything together with short cables. Those are too short and to put everything together at the end was a bit challenging._
![IMG_1414](https://user-images.githubusercontent.com/31905125/154853109-28bd7058-bbe5-48d1-b9fe-03bfaeec7ef7.JPEG)
# Mounting the display
First of all clean up your print to be able to fit the display in place easily and with no space between it and the front of the Base.
![IMG_1415](https://user-images.githubusercontent.com/31905125/154853114-089a7742-e10c-48e8-8dd4-216082bf1bec.JPEG)
Mount the display with display holder as shown on the picture bellow - the spec of the screws used is on the picture as well.
![IMG_1417](https://user-images.githubusercontent.com/31905125/154853118-133ccafd-ccfe-4770-85bd-2cc8ccaaae88.JPEG)
It should look like that:
![IMG_1418](https://user-images.githubusercontent.com/31905125/154853122-8e097a06-d32d-45a6-990d-839d66cf371d.JPEG)
# Kicker servo
First of all we are going to mount Kicker servo - using the screws provide with it. Please pay attention to the cable management.
![IMG_1419](https://user-images.githubusercontent.com/31905125/154853126-604f5fdd-7874-4819-9616-2250132efe45.JPEG)
# Y axis
Join the Y axis to the base as shown on the picture. I'm sorry for not specifying the screw further but I simply used what I've found in my workshop and I don't konw the exact specification. Just be careful as it goes directly to plastic! 
![IMG_1421](https://user-images.githubusercontent.com/31905125/154853130-a9546377-39dd-455d-8374-367f3dac13d4.JPEG)
# Induction probe
Prepare the induction probe...
![IMG_1422](https://user-images.githubusercontent.com/31905125/154853135-bb4f3c49-8375-4f57-bb89-b996ec5cc693.JPEG)
...shorten its wires and remove the most of the insulation as shown on the picture below.
![IMG_1423](https://user-images.githubusercontent.com/31905125/154853145-6c294fa1-97b3-454e-9eb9-383455894efa.JPEG)
Guide the induction probe wires through the hole as show in the picture.
![IMG_1424](https://user-images.githubusercontent.com/31905125/154853150-49efde57-258a-41b1-b57e-2cf50eb371bd.JPEG)
Prepare the thread for the fixing of induction probe with some suitable screw (the same as the most of the screws on Prusa printers). **Please be very careful at this point - there is just about 3 mm depth hole to hold the probe.**
![IMG_1425](https://user-images.githubusercontent.com/31905125/154853151-d24d08f8-a29b-4855-b152-de4a21ed8eb1.JPEG)
Fix the induction probe to the Y axis as shown on the picture. Be careful about the lenght of the screws used!
![IMG_1426](https://user-images.githubusercontent.com/31905125/154853154-1924f46e-5700-4daa-b222-1263fa66ca3d.JPEG)
# X & Y axis servos
Prepare the servo and parts which came with it as shown on the picture below.
![IMG_1427](https://user-images.githubusercontent.com/31905125/154853155-c74acaa4-5d9f-488c-960d-d64d0617735e.JPEG)
Assemble the servo as shown on the picture.
![IMG_1428](https://user-images.githubusercontent.com/31905125/154853160-91f48663-4499-4b79-bc83-297077623d96.JPEG)
Mount the servo to the Y axis to make proper threads in the Y axis body.
![IMG_1429](https://user-images.githubusercontent.com/31905125/154853167-1d8f0077-f7c8-4342-9126-0e263fc81798.JPEG)
And dismount it immediately as you have to shorten the screws which came with servo.
![IMG_1431](https://user-images.githubusercontent.com/31905125/154853179-b5a32c4f-fa88-44a7-a42a-bca7b9a1f4f1.JPEG)
Mount the servo back with shortened screws exactly as shown on the picture - just one side of it is fixed in place.
![IMG_1432](https://user-images.githubusercontent.com/31905125/154853183-9100911c-4edd-4fdf-9bdc-dc4fdd7fec04.JPEG)
Perform the same operation for X axis servo.
![IMG_1433](https://user-images.githubusercontent.com/31905125/154853189-55b606f2-b8b6-4011-bf45-22a2a4eb2b58.JPEG)
Organize wires a bit.
![IMG_1434](https://user-images.githubusercontent.com/31905125/154853195-2ae1f63d-4791-4fcc-a4db-6b98a4d184ee.JPEG)
Finish the wiring as described in wiring diagram and put everything together by connecting display, servos, mounting step-down convertor to its holder and sliding everything (SD card holder, Arduino and step-down convertor to its places in Base. It should finally look like that.

_Sorry for the picture quality and I'm sure that this step should be described mor in detail in the future._
![IMG_1435](https://user-images.githubusercontent.com/31905125/154853201-d3d4afc8-effb-4224-932d-b73a09deea70.JPEG)
# Arm
Prepare the arm you have chosen. There are all three currently avalable versions and material used for them on the picture below. Regarding the printable files provided:
1. Arm - is expected to be covered by the aluminium tape round pad. The very newest, haven't beet testing it yet, but looks very promising,
1. Armsiliconepad - is expected to be equiped with rounded 0.8 mm thickness silicone pad. I cut it from my wife's baking mat and fixed it with double sided thin (!) 3M tape. It gives great results - but I believe that the aluminium version above will speed up the blob cooling process.
1. Arm16mmPin - the original one, similar to BB3D Purge Mechanism. Standard 16 mm carpet pin is used for surface - see the picture for what I mean by that "standard carpet pin". It gives good results, but has some limitations. Don't forget to cut of the pin at the bottom when mounted!
![IMG_1438](https://user-images.githubusercontent.com/31905125/154853224-57a5ece8-6509-4a31-82bb-75ee2cd2a75a.JPEG)
# Horseshoe
Mount horseshoe to the arm of your choice as shown on the picture below.
![IMG_1439](https://user-images.githubusercontent.com/31905125/154853227-8d25976a-5970-48ec-b569-18d3f5c19f20.JPEG)
# Gears, kicker and connecting the axes
This is complex process which is going to be described in the close future. Don't just put everything together without appropriate calibration in advance - with the highest probability you'll burn your expensive servos by doing that. Special program have to be uploaded to Arduino first to move the servos to initial positions - it is very mandatory thing before mounting the gears and connecting the axes. Just contact me and I'll guide you through before the documentation will be updated.
![IMG_1440](https://user-images.githubusercontent.com/31905125/154853237-36437b8d-064b-407f-b414-267c80e86894.JPEG)
Mount both back covers.
![IMG_1441](https://user-images.githubusercontent.com/31905125/154853243-267b7fae-131c-4d1d-a84c-ba86dd968b29.JPEG)
# Done!
Congratulation! Your brand new Blobster is ready!
![IMG_1442](https://user-images.githubusercontent.com/31905125/154853251-3010fcc7-9d25-403d-ae48-88ae225f797b.JPEG)
![IMG_1443](https://user-images.githubusercontent.com/31905125/154853255-afd9de6e-0fb1-4b29-bb39-a08a6b123539.JPEG)
