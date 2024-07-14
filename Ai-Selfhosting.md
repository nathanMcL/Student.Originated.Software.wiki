```
ProtoType 08, Prototype_text, GPT_final
```


## What is Ai Self-Hosting?

AI self-hosting refers to the capability to run AI models on your own infrastructure rather than relying on cloud-based services.<br>
This can involve setting up the necessary hardware and software to train and run AI models locally.<br>
The process is autonomous to an extent but is heavily guided by the initial programming and ongoing training provided by human operators.

When I think about AI, particularly in the context of generating responses to user queries, we're often discussing models trained on large datasets that learn to predict the most likely response based on the input they receive. These AI models, like GPT (Generative Pretrained Transformer), use statistical probabilities to generate responses that are coherent and contextually relevant to the queries they receive.<br>

## 4/16/2024
added prototype-00. ' -00 ' is a current build from Ai-selfhosting course. 
I ran both prototypes within gitpod. Once I executed the first prototype the training files then unzip within the directory. which I thought was fine, I had created a .gitignore file.<br>
I was unable to commit and push my changes after I ran the prototypes.<br>
I had to exit out, get back into gitpod and redo my changes, then commit and push. <br>

Next time commit and push changes before running.<br>

You'll need to download the training images, labels, test images and labels, from Yann LeCun's website.

https://yann.lecun.com/exdb/mnist/ by using the following command:

```
curl http://yann.lecun.com/exdb/mnist/train-images-idx3-ubyte.gz -o train-images-idx3-ubyte.gz &&
curl http://yann.lecun.com/exdb/mnist/train-labels-idx1-ubyte.gz -o train-labels-idx1-ubyte.gz &&
curl http://yann.lecun.com/exdb/mnist/t10k-images-idx3-ubyte.gz -o t10k-images-idx3-ubyte.gz &&
curl http://yann.lecun.com/exdb/mnist/t10k-labels-idx1-ubyte.gz -o t10k-labels-idx1-ubyte.gz
```
After the .gitignore file is created, run the .gz unzip command:
```
gunzip *.gz
```

## Installed libraries
```
pip3 install Pillow  && pip3 install numpy && pip3 install pbjson
```
## 04/18/2024
FYI: I have to install the dependencies each time I log back into gitpod to work on the code.

## 04/19/2024
I was able to create the trainer on my local machine. It will run for a while to see what happens. <br>

## 04/22/2024
I have been able to save the epochs up to 50
```
Epoch 40: 1030 / 10000
Epoch 41: 1015 / 10000
Epoch 42: 1032 / 10000
Epoch 43: 1129 / 10000
Epoch 44: 1063 / 10000
Epoch 45: 1088 / 10000
Epoch 46: 1039 / 10000
Epoch 47: 1044 / 10000
Epoch 48: 1055 / 10000
Epoch 49: 1050 / 10000
```
It is good that I can reach Epoch 50. However, the percentage or accuracy of the images recognized  1050 / of the 10k training images used per Epoch should increase as it trains.

## 04/25/2024
created a ```dropout``` function.<br>
...But what is a ```dropout``` function?<br>
```
def dropout(self, x, level):
        if level < 0. or level >= 1:  # Level is the dropout probability
            raise ValueError('Dropout level must be in interval [0, 1).')
        retain_prob = 1. - level
        # We scale the activations at training time to keep the same expected sum of activations.
        sample = np.random.binomial(n=1, p=retain_prob, size=x.shape)
        x *= sample
        x /= retain_prob
        return x
```
In the context of this MNIST trainer, the ```dropout``` function manages the network's learning process by randomly deactivating a subset of neurons durning the traing phase.<br>
This is meant to prevent ```overfitting```. This ```overfitting``` can occur when a neural network model learns the training data too well and can perform poorly on new unseen data. <br>

But, how does the ```dropout``` function work?<br>
## 1. Probability Setting:<br> 
The dropout function accepts an input x (the activations from the previous layer) and a level, which represents the dropout rate. The dropout rate is the probability that each neuron’s output is set to zero. This rate must be between 0 and 1, where 0 means no dropout and 1 means complete dropout.<br>
## 2. Activation Retention: <br>
The function calculates the retain_prob as 1 - level, which is the probability of retaining a neuron's activation. For example, if the dropout level is 0.5, there’s a 50% chance that any given neuron will be retained (meaning, not dropped).<br>
## 3. Sampling:<br>
It uses a binomial distribution to randomly decide which neurons to keep (sample = np.random.binomial(n=1, p=retain_prob, size=x.shape)). In this sampling process, each neuron has an independent probability retain_prob of being retained.<br>
## 4. Application of Dropout:<br>
The function then applies this mask to the activations (x *= sample). This step sets the activation of dropped neurons to 0.<br>
## 5. Scaling:<br> 
Since on average a proportion retain_prob of the inputs are retained, this could lead to a lower total input to the next layer. To compensate for this reduction in input, the activations are scaled up by dividing by retain_prob (x /= retain_prob). This scaling is needed because it maintains the expected sum of the activations consistent whether dropout is applied or not, in theory, it should... stabilize the learning process.<br>

### Why implement this ```dropout``` function?
Implementing the dropout function helps by the training of mulitple neural networks with different architectures. The function does this by  randomly dropping different sets of neurons. This is repersents sampling from an ensemble of neural networks, which improves the gerneralization of the model.<br>
So... while the program is "training", ```dropout``` is not applied, the neurons are not dropped, and the full capabilities of the trained network are utilized. This helps the network make the most accurate predictions possible with the learned weight and biases.<br> 

## Evaluate Training Accuracy:<br>
I wanted to create an instance once the program is finished "training", that the ```Training Accuracy``` is printed. The Idea is to later, create a CSV log report of the training accuracy amoung other collectable data...<br> 
But for now... ```print```<br>
### Date & Time <br>
04/25/24 0935 <br>
```
   Training Accuracy: 70.29833333333333%
   Training Accuracy: 85.53%
```


```
def evaluate_accuracy(self, data):
        """Evaluate the network's accuracy on the provided data."""
        results = [(np.argmax(self.feedforward(x)), np.argmax(y)) for (x, y) in data]
        accuracy = sum(int(x == y) for (x, y) in results) / len(data) * 100  # I want to calculate the  accuracy as a percentage
        return accuracy
```
What the ```evaluate_accuracy``` function does is calculate how many total training labels are recognized out of the total training imaged used as a percentage.<br>


## 04/26/2024
### Log the Training Results

This function's purpose is to create a CSV file that logs training data once the program is complete.<br>
The ```log_training_results``` create a CSV file with the following headers: <br>
```
Date and Time, Total Epochs, Images per Epoch, and Training Accuracy
```
(sample csv)<br>
```
Date and Time,Total Epochs,Images per Epoch,Training Accuracy
2024-04-26 05:02:08,50,60000,53.059999999999995
```
## 05/06/2024

Implemented two features for the MNIST trainer.<br>
- Training and Validation sets
- Average time spent per Epoch

### Training and Validation
In machine learning, tasks like training a neural network, the dataset can be thought of in three parts:<br>
- Training set: Used to train the model.<br>
- Validation set: Used to adjust the parameters and avoid overfitting.<br>
- Test set: Used to test the mode's performance after the training process.<br>

The `validation_split` parameter in the MNIST trainer’s `network.py` script directly influences how the training data is split into training and validation sets. The parameter specifies the fraction of the training data to be used as the validation set. For example, a `validation_split` of 0.1 means that 10% of the training data is set aside for validation purposes, while the remaining 90% is used for training the model.<br>

### Okay... now how does the `validation_split` work?<br>

Within the Python `network.py` file, in the main method of the script `SGD` where the validation split is used.<br>

```
split_at = int(len(training_data) * (1 - validation_split))
validation_data = training_data[split_at:]
training_data = training_data[:split_at]
```
### nice!.. But what are the benefits of using a Validation Split in the MNIST trainer?<br>

- The validation set allows you to fine-tune the parameters like the learning rate, number of epochs, mini-batch size.<br>

- Overfitting occurs when a model learns the training data too well, including the noise and fluctuations in the data, to the extent that it performs poorly on new data. By monitoring the model’s performance on the validation set, you can stop the training early if the validation error starts increasing.<br>

- The validation process provides a feedback loop during training, giving insights into how well the model is learning and generalizing from epoch to epoch.

### Average time spent per Epoch

The Average time spent per Epoch or `average_epoch_duration` is pretty straight forward. Creating a timer within the main loop that marks time for each of the Epochs. Once the program has completed its training, the average time it took per Epoch will be printed to the terminal and the CSV file.<br>
```
end_epoch_time = time.time()  # End time for each epoch
epoch_duration = end_epoch_time - start_epoch_time
epoch_durations.append(epoch_duration)  # Append duration to list


 print(f"Average Epoch Duration: {average_epoch_duration} seconds, Final Accuracy: {accuracy}%")
```
![Screenshot (537)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/a0a0e32c-33bc-4881-846b-ac65f2511ef3)

![Screenshot (538)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/e69d9085-8611-41e3-8a79-632e2e4447f0)

## 05/08/2024
### The Art of War, By Sun Tzu 
`Prototype_text.py`

![Screenshot (541)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/ea39b1d7-424d-4bf9-b1ca-5d54a88afdd4)

## 05/12/2024

### Tokenization
Tokenize the words... `tokenizer = tiktoken.get_encoding`
What does it mean to tokenize the words?<br>

Tokenizing a word involves assigning numerical values to each word within the document, enabling the model to process and understand the text. Here's an example of how a large language model might tokenize the sentence "Cat mastering LLMs: Pawsitive progress, zero bugs!":<br>
```
[818] Cat
[818, 262] Cat mastering
[818, 262, 4252] Cat mastering LLM
[818, 262, 4252, 18250] Cat mastering LLMs:
[818, 262, 4252, 18250, 8812] Cat mastering LLMs: Pawsitive
[818, 262, 4252, 18250, 8812, 2114] Cat mastering LLMs: Pawsitive progress
[818, 262, 4252, 18250, 8812, 2114, 286] Cat mastering LLMs: Pawsitive progress,
[818, 262, 4252, 18250, 8812, 2114, 286, 617] Cat mastering LLMs: Pawsitive progress, zero
[818, 262, 4252, 18250, 8812, 2114, 286, 617, 34680] Cat mastering LLMs: Pawsitive progress, zero bugs
[818, 262, 4252, 18250, 8812, 2114, 286, 617, 34680, 27271] Cat mastering LLMs: Pawsitive progress, zero bugs!"
```

By tokenizing, the model converts words into numerical values, which allows it to efficiently process and generate responses based on those values.<br>

## 05/16/2024

## week 7

For process.py

Import dependencies:
```pip3 install --upgrade pip && pip3 install tiktoken && pip3 install pdfplumber```

and then...
```
sudo apt-get update
sudo apt-get install -y python3.9 python3.9-venv python3.9-dev
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.9 1
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.9 1
```

and then... ...
```
python3.9 -m venv venv
source venv/bin/activate

```

ok...and then... ... ...
```
pip install --upgrade pip
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu118

```

now I forgot...

## 05/17/2024

I was able to correctly import all the `process.py` & `dataloader.py` dependencies. After some help, I was able to ensure I was working out my correct WSL Ubuntu environment. Using local machine WSL virtual memory terminals... not sure how else to describe it.<br>

To test and see if the imports were installed I created a small python program, `test_torch.y`
 
```
import torch
from torch.utils.data import DataLoader, Dataset

print(torch.__version__)
print(DataLoader, Dataset)

```
After I troubleshot my way through running the program,<br>

I was able to get confirmation.<br>

```
2.3.0+cpu
<class 'torch.utils.data.dataloader.DataLoader'> <class 'torch.utils.data.dataset.Dataset'>
```

Now, I can start testing `process.py` & `dataloader.py`.

errors...<br>
	errors...<br>
		errors...<br>
I like errors...<br>

So, besides resolving my errors, I was able to compile week 7 program files.<br>

![Screenshot (553)](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/129904249/2f1a0769-0233-4640-b025-a48bb0c87c08)

![Screenshot (554)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/f84b097b-cbca-46b8-9cfc-2c25585aef62)


Next up:
What does this `Token ID:` mean?

```
Token ID:
 tensor([[  547,  4030,  3938,  9322],
        [ 4411,   600,   258,  8534],
        [  515,  6738, 45529,    13],
        [   64,  1659,   198, 22602],
        [23893,  2024,    11,   271],
        [  329,   340,   198,  1326],
        [ 4625,  1169,  1941,    21],
        [47247, 41603, 19187,   436]])
```
## 05/22/2024 Week-08
How do I increase the size of the tensor deminsions?<br>

![Screenshot (567)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/83189244-076f-4c86-9bcf-774a99b38e9d)

## 05/25/2024
The `tensor` from the `Token ID:` from the previous days(05/17/2024) entry, is a multi-dimensional array of numerical values used to represent different aspects of the text data. <br>
```
Token ID:
 tensor([[  547,  4030,  3938,  9322],
        [ 4411,   600,   258,  8534],
        [  515,  6738, 45529,    13],
        [   64,  1659,   198, 22602],
        [23893,  2024,    11,   271],
        [  329,   340,   198,  1326],
        [ 4625,  1169,  1941,    21],
        [47247, 41603, 19187,   436]])

```
in this tensor, each numerical value is a token ID that corresponds to a specific word ro subword token derived from the text dataset "The Art of War" by Sun Tzu. The process of tokenization converts the text into these numerical values. This allows the LLM to process and understand the text.<br>

- Rows & Columns: Each row in the tensor is a sequance of token IDs, where each ID corresponds to a token in the text.<br>
- Tokens: Tokens are values assigned to words within the data set. So, the token ID `547` could correspond to the word "war", and `4030` might correspond to the word "strategy."
- Each ID is mapped to a specific word or subword in the tokenizer's vocabulary data set.
 

## 05/28/2024: `Project_LLM/week-10`<br>
### `GELUactivation.py`<br>
Pg 122: 4.3: Implementing the GELU activation function. <br>
GELU is a small neural network submodule that is used as part of
the transformer block in LLMs.<br>
The image shows the GELU gradual non-linear curve from zero compared to the ReLU's sharper corner at zero.<br>
"<br>
the ReLU activation function has been used in deep learning due to its simplicity and effectiveness across various neural network architectures. However, in LLMs, several other activation functions are employed beyond the ReLU activation function. An example is GELU (Gaussian Error Linear Unit).<br>
GELU is a more complex and smooth activation function that incorporates the Gaussian linear units, respectively. They offer improved performance for deep learning models, unlike the simpler ReLU.<br>
"<br>
![Screenshot (572)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/91b6c2c9-ce2e-4843-ab94-61e2738a5297)


"<br>
Looking at the resulting plots, ReLU is a piecewise linear function that outputs the input directly if it is positive; otherwise, it outputs zero. GELU is a smooth, non-linear function that approximates ReLU but with a non-zero gradient for negative values.<br>
"<br>

"<br>
The smoothness of GELU, as shown, can lead to better optimization properties during training, as it allows for more nuanced adjustments to the model's parameters. In contrast, ReLU has a sharp corner at zero, which can sometimes make optimization harder, especially in networks that are very deep or have complex architectures. So, unlike RELU, which outputs zero for any negative input, GELU allows for a small, non-zero output for negative values. This characteristic means that during the training process, neurons that receive negative input can still contribute to the learning process.<br>
"<br> 
(Words transcribed from Buld a Large Language Model (from scratch)) By: Sebastian Raschka.<br>

### `GELU_ReLU.png`
![Screenshot (573)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/5e7ba08e-39d9-438b-9309-2254a0b2e185)

## 05/31/2024
### It's Alive! ALIVE!! well sorta :)
10 Epoch training cycle.<br>
![Screenshot (582)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/5ccfa8d5-8d65-44a0-9c7e-0974770241b6)

##Training loss VS. Validation loss
![Screenshot (583)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/d8d9844e-eec6-420f-90b6-9123a041f0e6)

- Training Loss: The training loss decreases steadily, indicating that the model is learning from the training data.
- Validation Loss: The validation loss decreases initially but then begins to plateau, which might indicate that the model is reaching its capacity to generalize from the training data.

## Training_log.csv
![Screenshot (584)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/1c683662-f739-4aae-b2d3-fd5c0cc25f48)

## 06/01/2024
While pondering...<br>
Updates:<br>
- Find another source to incorperate into the data set, so that `gpt_train.py` uses multiple sources from the `resources` directory.<br>
- update `GPTLogging` to process the additonal `resources` data.<br>
- update `gpt_train.py` to handle using additional `resources`.<br>

### 06/01/24 1500 `Chat_log`
After producing three seperate training models and using the models in `GPT_gabba.py` as its sources for producing a response. Currently the response dosesn't make since, see the following screenshot.<br>

![Screenshot (586)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/e4fd6af3-8e83-4dec-bbd2-70b86bed4488)

- After searching things up, I learned that I can adjust the `OTHER_SETTINGS` parameters.<br>
```
OTHER_SETTINGS = {
        "learning_rate": 1e-4,  # Original value was: 5e-4,
        "num_epochs": 20,       # Increase number of epochs from 10 to 20
        "batch_size": 4,        # Increase the batch size
```
- By slowing down the rate the model learns it should make the learning process more stable.<br>
- Increasing the number of epochs from 10 to 20, the model has more opportunities to see the training data, this can help it learn better patterns.<br>
- A smaller batch size provides more updates per epoch and can improve generalization, but too small batch sizes can lead to noisy updates. Larger batch sizes provide more stable updates but can require more memory.<br>

## 06/02/2024 Killed!!!
![Screenshot (588)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/d5e40d5d-54b0-4fc7-a45e-ff55186f92c1)
- Because I have added more resources that are used while training, with a batch size of 4, and a learning rate of 3e-4. The amount of new resources to process, tokeninze, create new weights and bias, etc... With the batch rate at 4 uses more memory and system hardware resources, and well my local machine needs more power!!! <br>
- The message "Killed" might indicate that the program was terminated by the system, because the excessive memory usage or running out of available resources. Training large models like GPT can be very resource-intensive, especially with increased batch sizes and longer training durations.<br>

`gpt_train_loss.pdf`
![Screenshot (589)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/ce788f57-2957-45d1-ab15-9ff1f23a78bf)

- With the additional data set resources, more epochs, slower learning rate.<br>
```
OTHER_SETTINGS = {
        "learning_rate": 3e-4,  # Original value was: 5e-4,
        "num_epochs": 20,       # Increase number of epochs from 10 to 20
        "batch_size": 2,        # Increase the batch size or Decrease. 
        "weight_decay": 0.1
    }
```
- I am trying to figure out how to stabilize the `Training loss` as it decreases.<br>
- I like how the `Validation loss` has lowered, but I think that is due to the increased data set...<br>
- I am not sure if the `Validation loss` should have dropped that dramatically, then it starts to plateau before rising again.<br>

## 06/05/2024

Attemping to train `gpt_train.py` in gitpod... must install dependancies each time... <br>
```
pip install matplotlib && pip install tiktoken && pip install torch && pip install pdfplumber && pip install joblib
```
Next, I needed to change the resource file paths to reflect the GitHub / GitPod environment.<br>

### Class repo version
```
resource_files = [
        "/workspace/upper-division-cs/ai-24sp/assignments/NathanMc/Prototype_text/resources/ArtOfWar.pdf",  # The Art of War, By Sun Tzu
        "/workspace/upper-division-cs/ai-24sp/assignments/NathanMc/Prototype_text/resources/BlueBookTP600-4.pdf",  # New recurit, Basic Training book
        "/workspace/upper-division-cs/ai-24sp/assignments/NathanMc/Prototype_text/resources/LDRSHIP_ARN36735-FM_6-22-000-WEB-1.pdf",  # Army Leardership
        "/workspace/upper-division-cs/ai-24sp/assignments/NathanMc/Prototype_text/resources/DrillandCer_ARN32297-TC_3-21.5-000-WEB-1.pdf",  # Army Drill and Ceremonies
        "/workspace/upper-division-cs/ai-24sp/assignments/NathanMc/Prototype_text/resources/PhysFitARN30964-FM_7-22-001-WEB-4.pdf" # Army Physical Readiness Training
    ]
```
### Personal Repo version
```
try:
        resource_files = [
            "/workspace/Student.Originated.Software/Ai_SelfHosting/Prototype_LLM/resources/ArtOfWar.pdf",  # The Art of War, By Sun Tzu
            "/workspace/Student.Originated.Software/Ai_SelfHosting/Prototype_LLM/resources/BlueBookTP600-4.pdf",  # New recurit, Basic Training book
            "/workspace/Student.Originated.Software/Ai_SelfHosting/Prototype_LLM/resources/LDRSHIP_ARN36735-FM_6-22-000-WEB-1.pdf",  # Army Leardership
            "/workspace/Student.Originated.Software/Ai_SelfHosting/Prototype_LLM/resources/DrillandCer_ARN32297-TC_3-21.5-000-WEB-1.pdf",  # Army Drill and Ceremonies
            "/workspace/Student.Originated.Software/Ai_SelfHosting/Prototype_LLM/resources/PhysFitARN30964-FM_7-22-001-WEB-4.pdf" # Army Physical Readiness Training
    ]
```
### Gitpod `gpt_training.py` <br>
I uploaded the most recent CSV data from my local machine. With training in gitpod I hope to see different out put.<br> 
I was only able to get up to epoch 7 before gitpod timedout.<br>

## 06/06/2024
### GPT_final_two<br>
`gpt_train.py`<br>
Multithreading for Data Loading:<br>
From `gpt_train.py` the function `load_data_parallel` & in `previous_chapters.py` the function `GPTDatasetV1`.<br>

- Using the multiprocessing module to parallelize the process of loading data from multiple PDF files.<br>

- load_data_parallel function utilizes `multiprocessing.Pool` to distribute the file loading task across multiple CPU cores.<br>

- Each file is processed by the `load_single_file` function, which reads the text from the PDF using pdfplumber.<br>

### Benefits of the Multithreading and Caching Implementation:<br>
Improved Data Loading Speed:<br>
- By using multiple CPU cores to load PDF files in parallel, the data loading process becomes much faster compared to a single-threaded approach.
Reduced Computation Time:<br>

- Caching the results of tokenization and chunk processing ensures that repeated executions with the same data do not require re-computation, saving time.
Efficient Resource Utilization:<br>

- Utilizing the full computational capacity of the CPU improves overall performance and efficiency of the data loading and preprocessing steps.<br>

## 06/09/2024
### GPT_final_two<br>
On my local machine.<br>
![Screenshot (597)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/3d999b8d-380a-429b-881f-a5172fdccee1)
![Screenshot (598)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/a5bd49af-e395-4c54-947b-56e079c72865)

 
While the LLM `gpt_train.py` training program is running it consumes the devices resources, in this particular case, my Windows Surface Book 2. <br>
Running a LLM on a laptop, requires me to stop or close unnessisary programs, processes, etc that may be running. With more Ram, Memory, and a better Graffics Card I can imagine the program running quicker, and not being killed by the system due to lack of resources.<br>
<br>
### Image is a screenshot of my system performance during training.
<br>

```
My Windows Surface Book 2 with an Intel(R) Core(TM) i7-8650U CPU cores:

Number of Cores: 4
Number of Threads: 8 
```

![Screenshot (600)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/c1baa39a-7256-4b0d-b13a-aec39775cf0c)

- Besides other factors regarding my system... I need to see whats up with the graphics card configuration...
- The CPU and Memory: The high CPU and memory usage are consistent with the demands of training an LLM. My CPU's multi-core and multi-threading capabilities are being used effectively, but the system is nearing its memory limits.<br>

## 06/10/2024
### The upgrade
Now using a Windows Surface Studio 2<br>
64gb<br>
2TB<br>
4060GPU<br>
After a couple training iterations, This computer handles running `gpt_train.py` so much better.<br>

### `gpt_train_loss.pdf`
- This `gpt_train_loss.pdf` image similar to my previous entries, shows that over 20 Epochs the `blue` `training loss` decreases with a wide positive and negative lined curve.<br>
- Notice the `orange` `validation loss`, as it drops it begins to curve about 2.5 Epochs and starts to raise at about 6 Epochs and platue after 15 Epochs.<br> 

![Screenshot (1)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/960409e9-22bd-49c7-b077-78d3b592edd2)

- Why does the validation loss raise?<br>
- The trainer starts to overfit...<br>
### Configurations:
- `num_workers=2  # Use multiple worker threads`
- ``` OTHER_SETTINGS = {
        "learning_rate": 3e-4,  # Original value was: 5e-4,
        "num_epochs": 20,       # Increase number of epochs from 10 to 20
        "batch_size": 2,        # Increase the batch size or Decrease. 
        "weight_decay": 0.1
    }```


## 06/15/2024

### Training Config:

```
line: 88: accumulation_steps=2):  # Original value was: 4, Changing the value to 2 will increase the frequancy of updates.
lines: 235/245: num_workers=2  # Use multiple worker threads.
 GPT_CONFIG_124M = {
        "vocab_size": 50257,    # Vocabulary size
        "context_length": 256,  # Shortened context length (orig: 1024)
        "emb_dim": 768,         # Embedding dimension
        "n_heads": 12,          # Number of attention heads
        "n_layers": 12,         # Number of layers
        "drop_rate": 0.2,       # Dropout rate. Original value was: 0.1
        "qkv_bias": False       # Query-Key-Value bias
    }

    OTHER_SETTINGS = {
        "learning_rate": 3e-4,  # Original value was: 5e-4,
        "num_epochs": 20,       # Increase number of epochs from 10 to 20
        "batch_size": 4,        # Increase the batch size or Decrease. Original value was: 2
        "weight_decay": 0.2     # Original value was: 0.1
    }


```
### Reminder
- Change number of workers to 4
- Run the program again...

### gpt_train_loss_config_3e4b with two workers.
![Screenshot (2)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/398131d4-8c70-4fbe-9e5a-ca441f6c89e6)


## 06/16/2024 The Swap...
- `gpt_train.py`, `previous_chapters.py` & `GPT_gabba.py` currently uses gpt2 which is a smaller pretrained model, that I believe will not return a user query with a response to the question asked(see `chat_log.csv`). The gpt2 model to me is more of a training model, so that an engineer can see how things work. For instance, to self-host `GPT 4o` That would require so much more computational power than my 64gb 4060GPU. That said, I think I want to try and swap out the code components that use the `gpt2` model for a larger Generative Pretrained Transformer, the `gpt2-xl`.<br>
- I tested the gpt2-xl on huggingface, with my test phase from `gpt_train.py`. I did not receive a direct response to my question.
- Collecting the data and seeing the difference in small versus a larger model.<br>

 ### GPT-2 XL
 - The XL has a 1.5B parameters version of GPT-2, a transformer-based language model created and released by OpenAI. This model is pre-trained on the English language using a causal language modeling (CLM) objective.<br>

### Desirable outcomes...
- The program runs without being killed by the OS, due to resource consumption.
- Three trained models with CSV & pdf data.
- `GPT_gabba.py` returns a reasonable response to a query... This could be anything, a sentence that makes sense...<br>
- Bonus if it pertains to the user query.<br>

## 06/20/2024 fun, while it lasted...
So, I shot for the stars again.<br>

- This GPT2-xl, computationally is very large, and then once the program runs, the amount of hardware resources that are being utilized is alot, ahhhh...lot.<br>

- After altering locally, `gpt_train.py`, so it uses the `GPT2-xl` version from Huggingface<br> (see `GPT2_xl` within the Project_LLM directory).

- The following are ruff, minimum harware considertions for a `GPT2-xl` transformer:
  ```
  GPT-2 XL (1.5B parameters)
  GPU: NVIDIA GPU with at least 24 GB of VRAM (e.g., RTX 3090, Titan RTX).
  RAM: 128 GB of system RAMStorage.
  SSD with at least 300 GB of free spaceCPU.
  High-end multi-core CPU (e.g., Intel i9 or AMD Ryzen 9 Threadripper).
  CUDA and cuDNN: Installed and compatible with the GPU and PyTorch version
  ```
- I need to scale back the size of the model I want to try and swap out.
- I should attempt to test the `GPT2-medium`, the minimum system requirements are more feasible for conducting training of that vesion. <br>

```
GPT-2 Medium (345M parameters)
GPU: NVIDIA GPU with at least 12-16 GB of VRAM (e.g., RTX 2080 Ti, RTX 3080).
RAM: 32 GB of system RAMStorage.
SSD with at least 100 GB of free spaceCPU. Modern multi-core CPU (e.g., Intel i7 or AMD Ryzen 7)
CUDA and cuDNN: Installed and compatible with the GPU and PyTorch version
```
## 06/22/2024 Happy Compromises...
 - So, as I mentioned previously, the GPT2-XL requires a machine that can run the much larger GPT2-XL version. I did still gut `gpt_train.py`, and `previous_chapters.py` to implement the needed code for the GPT2_XL to run, named 'GPT2_xl'. <br>

- I created a new directory, named: `GPT_small` \ `GPT_final_small` that I copied over the necessary files from `GPT_final_two` directory.<br>

- `GPT_small` is my current working AI trainer. The purpose is to have a working copy that I can continue to modify, tweak, finetune, and test.<br>

- Testing out different configurations, and collecting the data from the data logging scripts on a small Transformer would allow me to also implement the same techniques on a larger Transformer model.<br>

### GPT_small

- While typing code, attempting to run the program, collecting data, implementing new functions, and tweaking the original code further... I started to observe my CPU Task Manager Performance metrics, and I started thinking about how my CPU is handling this small GPT.<br>
-- Does the memory usage fluctuate while the GPT trains?<br>
-- When there is a `Validation loss`(like when it starts to rise) and `Training loss`(Those positive spikes along the downward gradient curve) is there a drop in any of the system performance metrics?<br>

I had the idea to create another Python script. This GPTSystemLogging.py script is meant to log additional metrics about the Operating System `Before`, `During` & `After` training. Previously while attempting to train the GPT2 on my Windows Surface Book2 I noticed how much of the computing resources were being used. The temperature was hot! And the same goes for my Windows Studio. I want to see how the hardware resources are being used by logging an `Event`:<br>

- `Before`, the train starts a snapshot is taken.
- `During`, while the program is running, at set intervals. A snapshot is taken.
- `After`, once the last epoch has been completed and logged. A snapshot is taken
  
### GPTSystemLogging.py
- Creates a CSV file with these headers:<br>

- The Event, Name, Date & Time, Available RAM (GB), Available Memory %, The GPU name, GPU Memory (MB), and Temperature in Celsius and Fahrenheit (C / F).
- The `Event` will tell what type of training event it was (`Before`, `During` & `After`).
- The `Name` is of the Device. 
- The `Date & Time` is logged for each event entry.
- The `Available RAM (GB)` is a snapshot of its state during the logging process.
- The `Available Memory (%)` is a snapshot of the current memory percentage.
- The `GPU Name` is logged for identification.
- The `GPU Memory (MB)` is a snapshot of the GPU's Memory.
- The `Temperature` is logged to track the device's physical health

GPTSystemLogging.py will log the before metric, during metrics, but for the Event `After` Training, the script computes the average usage before and after, Available RAM (GB), the average Available Memory (%), The average GPU Memory, and average Temperature.<br>

- I hope.lol, the program has not completed running as I type this. :)
![Screenshot (3)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/c81ecaa9-12af-4ba7-a50c-60863946f1ec)

### 0855 Feed the Machine!
- After searching things up, I learned that not having a large diverse enough data set could have a factor in the `Validation Loss`'s overfitting that leads to over `Generalization`.
- This has a factor in why there is a rise in the `Validation Loss`.
- So...add more data...
- I did source the U.S. Army: Food Service, Nutrition, & First-Aid manuals to add to my dataset...But I need more...

### Before additional resources were added
config:
- accumulation_steps=4
- num_workers=4+4+4 (Four works at each location)
```
GPT_CONFIG_124M = {
        "vocab_size": 50257,    # Vocabulary size
        "context_length": 256,  # Shortened context length (orig: 1024)
        "emb_dim": 768,         # Embedding dimension. Orignial value was: 768.
        "n_heads": 12,          # Number of attention heads. Orignial value was: 12 
        "n_layers": 12,         # Number of layers. Orignial value was: 12
        "drop_rate": 0.1,       # Dropout rate. Original value was: 0.1
        "qkv_bias": False       # Query-Key-Value bias
    }

    OTHER_SETTINGS = {
        "learning_rate": 4e-4,  # Original value was: 5e-4,
        "num_epochs": 20,       # Increase number of epochs from 10 to 20
        "batch_size": 4,        # Increase the batch size or Decrease. Original value was: 2
        "weight_decay": 0.1     # Original value was: 0.1
    }
```
![Screenshot (4)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/9cc91a49-b086-46b3-8d96-05eaf7509612)

### After adding additional resources
![Screenshot (5)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/943b4880-1fce-4b9d-9262-654753354a89)

## 06/23/2024 Python Library errors 😔

So... ... How do I explain the problem...
- When creating the `GPTSystemLogging.py` to log the operating system metrics: `Before`, `During`, & `After`.<br>
I had to install / import `GPUtil`, But...<br>
Today I received an error message when I attempted to run the program. I had not received any previous traceback messages regarding any issue with logging the GPU data.<br>

`ValueError: invalid literal for int() with base 10: Failed to initialize NVML: N/A`<br>
What I think this means, is that the library that handles or logs my GPU Nvidia data, now has some issue preventing it from being used to log my GPU data as it had previously.<br>
- So far, I created an `Exception` for the `get_system_stats` method that will log " N/A " if the `import GPUtil` is not functioning as it should.

```
def get_system_stats(self):
        mem = psutil.virtual_memory()
        try:
            gpus = GPUtil.getGPUs()
            gpu_info = gpus[0] if gpus else None
            gpu_name = gpu_info.name if gpu_info else "N/A"
            gpu_memory = gpu_info.memoryFree if gpu_info else "N/A"
            gpu_temp_c = gpu_info.temperature if gpu_info else "N/A"
            gpu_temp_f = (gpu_temp_c * 9/5) + 32 if gpu_temp_c != "N/A" else "N/A"
            if gpu_temp_c != "N/A":
                self.temperature_celsius.append(gpu_temp_c)
        except Exception as e:
            gpu_name = "N/A"
            gpu_memory = "N/A"
            gpu_temp_c = "N/A"
            gpu_temp_f = "N/A"
```
  

- The `GPTSystemLogging.py` script has previously logged the GPU data, so I am not sure what happened at the moment.
![Screenshot (6)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/f3272439-393b-4cae-a8af-19a43c5c92f1)

### 06/24/2024 Troubleshoot powpow
- Did a `sudo apt update && sudo apt upgrade`, hoping it would resolve the issue of not logging the GPU data.
- installed the `cuda toolkit` library
- try uninstalling the dependancies and re-install(I don't like this option).
- read on-line, that `GPUtil` may need to be using WSL2 kernal...
> I downloaded WSL2 files, set the WSL2 to be used though the admin-terminal.<br>
> I have not proceeded, the instructions on how to switch from using WSL to WSL2 kernal are challenging to sort out ATM.<br>

## 06/26/2024 Eight Batches!

- Still investigating the issue of not being able to log the GPU data.

### Learning to fine-tune

config:<br>
> - `accumulation_steps=4`<br>
> - `num_workers`=4+4+4 (Four workers at each location)<br>

```
GPT_CONFIG_124M = {
        "vocab_size": 50257,    # Vocabulary size
        "context_length": 256,  # Shortened context length (orig: 1024)
        "emb_dim": 768,         # Embedding dimension. Orignial value was: 768. Test the value: 1024.
        "n_heads": 12,          # Number of attention heads. Orignial value was: 12. Test the value: 16.
        "n_layers": 12,         # Number of layers. Orignial value was: 12. Test the value: 24.
        "drop_rate": 0.3,       # Dropout rate. Original value was: 0.1. lower value for larger datasets, higher value for smaller datasets.
        "qkv_bias": False       # Query-Key-Value bias
    }

    OTHER_SETTINGS = {
        "learning_rate": 3e-4,  # Original value was: 5e-4,
        "num_epochs": 25,       # Increase number of epochs from 10 to 20
        "batch_size": 8,        # Increase the batch size or Decrease. Original value was: 2
        "weight_decay": 0.05     # Original value was: 0.1
    }
```
gpt training loss<br>
![Screenshot (7)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/cacd77a8-0231-4371-8bb6-24840ff49676)
GPT OS system log<br> 
![Screenshot (8)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/2bccc4fd-a5b7-4bae-8281-02a7e93b92c8)

### 8-batches...
- The choice of using 8-batches during training appears to be a critical factor influencing the generalization capabilities of the small GPT-2 model.<br>
- When training with this setting, the validation loss is noticeably reduced, indicating that the model is better at predicting unseen data. This reduction in validation loss demonstrates improved generalization, which means the model is not just memorizing the training data but is also learning patterns that apply to new data.<br>
- Training with 8-batches helps achieve lower overall loss, making the model more effective and reliable.<br>

## 06/28/2024 WorkStations
- An example of top-shelf Workstations for AI/ML training...
  ![Screenshot (11)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/41fea69b-3239-4df0-8999-8963b2c06f2a)

## 07/05/2024 Early Stopping...
### EarlyStopping.py

### What... is `Early Stopping`?<br>

> - `Early Stopping` is a technique, implemented that is triggered once the `validation loss` has risen or has not improved over a set `epoch` duration determined by the `patience`.<br>

> - If `EarlyStopping` is triggered,  due to the `validation loss` not improving, training is stopped early to prevent overfitting and save computational resources.<br> 

- This implementation of Early Stopping includes:

> - Saving the model with the lowest validation loss for potential future use...<br>
> - Logging of the `validation loss` and the conditions under which early stopping was triggered.<br>


### Why... should I implement Early Stopping??<br>

> - So far from what I understand is that... Using this technique, once saved (at the final epoch), the instances where `EarlyStopping` was not triggered are saved as the `model.pth`... TBC...

### But... why though???

- Time:

> - Reduced Training Time: By stopping the training process when the model stops improving, you can avoid unnecessary epochs.<br>

- Computing Power:

> - CPU/GPU Utilization: Training deep learning models can be resource-intensive, often requiring significant CPU and GPU usage. By halting training early, you free up these resources sooner.<br>

> - Energy Consumption: With less computing power being used over time, there is also a reduction in energy consumption, which can be significant for large models and long training periods.<br>

- Memory Usage:

> - Reduced Memory Load: Training a deep learning model involves maintaining data in memory, including training data, model parameters, and gradient information. Early stopping reduces the duration these resources need to be allocated.<br> 

- Storage:

> - By creating `checkpoint.pth`, saving only the best-performing model during training, I can attempt to avoid storing unnecessary intermediate models, this can save disk space...<br>

![Screenshot (15)](https://github.com/nathanMcL/Student.Originated.Software/assets/129904249/9d90dd98-4cba-4249-925f-7108cdfc2a85)


## TODO:
- Always Seek Improvements
- Practice creating unit tests

### Resources

### Build a Large Language Model (from scratch) By: Sebastian Raschka
- https://livebook.manning.com/book/build-a-large-language-model-from-scratch/welcome/v-6/5 <br>
### Github
- https://github.com/rasbt/LLMs-from-scratch
### Online
- https://huggingface.co/openai-community/gpt2
- https://huggingface.co/openai-community/gpt2-medium
- https://huggingface.co/openai-community/gpt2-xl


## How to run our demo
Example of how you can run the program once you have navigated to the directory.
```python3 prototype-00.py```<br>
```python3 train.py```<br>
```python3 process.py```<br>
```Python3 gpt_train.py```<br>
```Python3 GPT_gabba.py```<br>

## Challenges we ran into

Hardware resources...







## What is next for the project

...


