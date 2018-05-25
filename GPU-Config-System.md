A GPU config system helps us, in case we want to change quality settings of our app depending on the installed GPU or want to prevent it from running on certain GPUs ... or just because the drivers are too old.

At the moment the GPU config system works in a way that it checks for the vendor id and the GPU id and then provides a classification in Ultra, High, Medium, Medium-Low, Low, Office. This way an app can offer the level of support a GPU should receive.

In case certain GPUs cannot run the application sufficiently, a message can be sent to the user to indicate that.

Look for GPU.cfg, an ASCII file that holds a wide range of GPUs with classifications.