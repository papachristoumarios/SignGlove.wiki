2. Implementation of the Project

2.1 Material

The creation of the gauntlet gloves was mainly done with the use of simple objects, namely a bicycle glove, various common objects (such as finger rings), an Arduino Uno and flex sensors, which also constituted the most important part of the material for the purpose of the project. These sensors, which act as variable resistors, were added to each finger and held back using rivets and dashes to ensure a sufficient stability. Between their ends, a potential difference was created that we could scan through the analog inputs of Arduino and send it to the smartphone via a serial connection.


Figure 1: Indicative photos of the construction
2.2 Software

The piece of our software project consisted of creating a cross-platform smartphone application to identify gestures, record them on the screen, and text-to-speech -Speech (TTS) software. The writing of the source code was done in Python language, since its ease of use and application development speed fit perfectly into the tight time frame of the event. Also, our requirement to create a cross-platform application has contributed significantly to the choice of the particular language for writing the code. As regards the development of the Graphical Interface Environment (GUI), the Kivy library was used, which easily allowed us to create the graphical environment necessary for the group's needs. Finally, the software runs on a Python interpreter, of course, but it is not possible to block an APK to transfer it to other Android devices that do not have a language interpreter installed.


Figure 2: (left, center) Graphical interface environment (GUI) on Android Smartphone and (right) Client program running on PC.

In particular, our application has the ability to "learn" learning to learn nodes that are to be recognized in the recognition phase. In this process, for each given symbol of the alphabet, based on the data from the sensors, specific number intervals are used which are then used in the recognition phase. More specifically, in this final phase of identification of the nodes, for each symbol the arithmetic output of each sensor is controlled and the set of the sensors belonging to the respective predetermined intervals is detected. If this set contains sufficient data, then the algorithm considers that the corresponding alphabetical symbol is activated and then prints it on the screen. The simplicity of this algorithm is due, on the one hand, to tight deadlines, on the other hand to complexity (mainly computational) involving more complex algorithms such as machine learning and calibration procedures to achieve "more natural" (see Future Extensions). In addition, the integration of the smartphone into the user's bar allowed us to add extra moves (such as saying the word with 90 degrees or, in the future, changing to "number input mode" with a nod) .

Finally, our implementation also has a client to speak the words from the smartphone / computer of the interlocutor via Bluetooth, for the full autonomy of the interacting users.