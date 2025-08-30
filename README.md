# Predicting-Building-and-Floor-using-k-Nearest-Neighbors-and-Multi-Layer-Perceptrons
Used Wi-Fi signals to solve a classification problem. Predicted the correct Building ID and FLOOR within that building

Used UJIIndoorLoc dataset. 
Features (Input):
520 WAP features: These are the RSSI values from 520 different Wi-Fi access points.
Labels (Output):
BUILDINGID: The unique identifier for the building.
FLOOR: The floor number within the building.

"No signal" values (recorded as 100) were replaced with a very weak signal value (-105).
All signal strengths were scaled to a range between 0 and 1 using MinMaxScaler.
Label Encoding:
Used LabelEncoder to be sure that building, floor values are numbers
For the MLP model, these integers were further transformed into a one-hot encoded format.

To classify a building, the k-NN algorithm finds the 'k' most similar WAP values in the training set and looks at their building labels and picks the most frequent building among them.

A Dense input layer with 256 neurons and relu activation.
A Dropout layer (rate of 0.3) to prevent overfitting.
A second Dense hidden layer with 128 neurons and relu activation.
Another Dropout layer (rate of 0.3).
A final Dense output layer with a neuron for each building and softmax activation to produce classification probabilities.

To classify a floor, the k-NN algorithm finds the 'k' most similar WAP values in the training set and looks at their floor labels and picks the most frequent building among them.

Used the exact same architecture as the building classifier

KNN outperformed MLP
