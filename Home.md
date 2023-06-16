      import numpy as np

      from tensorflow import keras

      from tensorflow.keras.datasets import mnist

      from tensorflow.keras.models import Sequential

      from tensorflow.keras.layers import Dense, Dropout

      from tensorflow.keras.optimizers import Adam

`Load the MNIST dataset`

     (x_train, y_train), (x_test, y_test) = mnist.load_data()

`Preprocess the data`

     x_train = x_train.reshape(-1, 784).astype('float32') / 255.0

     x_test = x_test.reshape(-1, 784).astype('float32') / 255.0

     y_train = keras.utils.to_categorical(y_train)

     y_test = keras.utils.to_categorical(y_test)

`Create a sequential model`

    model = Sequential()

    model.add(Dense(512, activation='relu', input_shape=(784,)))

    model.add(Dropout(0.2))

    model.add(Dense(512, activation='relu'))

    model.add(Dropout(0.2))

    model.add(Dense(10, activation='softmax'))

`Compile the model`

    model.compile(loss='categorical_crossentropy,

    optimizer=Adam(),

    metrics=['accuracy'])

`Train the model`

    model.fit(x_train, y_train,

    batch_size=128,

    epochs=10,

    verbose=1,

    validation_data=(x_test, y_test))

`Evaluate the model`

    loss, accuracy = model.evaluate(x_test, y_test, verbose=0)

    print('Test loss:', loss)

    print('Test accuracy:', accuracy)

### Summary

This code first imports the required libraries. Next, we load the MNIST dataset and preprocess it by reshaping the input image and normalizing the pixel values. Labels are one-hot coded using the to_categorical function.

Then use Keras' her Sequential class to create a sequential model and add layers to it. In this example, there are two hidden layers of 512 units each, which are closely connected. Also, a dropout level is added to reduce overfitting. The final output layer has 10 units (corresponding to 10 digits) with softmax enable.

After creating the model, compile the model by specifying the loss function, optimizer, and scoring metric. In this case, we use the categorical cross-entropy as the loss function and the Adam optimizer and tracking accuracy as the metric.

The model is then trained using a fitting method, given the training data, batch size, number of epochs, and validation data. After training, use the evaluation method to evaluate the model against the test dataset and output the test loss and test accuracy.

This is a simple example to help you get started with deep learning using Keras and TensorFlow. You can customize and extend this code for different datasets and models according to your specific needs.

