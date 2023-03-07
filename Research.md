# Research
## [RxJava](https://github.com/reativex/rxjava) 
_prepared by Ilgaz Er_

### Introduction 

The Java package RxJava is a library for writing asynchronous and event-driven programs in Java. The library is built on "Observables" and "Observers" that allow users to emit, process, and subscribe to a flow of events or objects.

### Pros

- RxJava has extensive documentation, explaining all the classes and concepts in the library, using graphics as well as text. In many cases, visual documentation helps explain concepts better than the text.
- The library offers a mix of simple and complex functionality and manages to hide away the complexity until the user requires it.
- There is an emphasis on extendability and many other libraries, especially in the Android ecosystem, offer support for RxJava.

### Cons

- RxJava is not very intuitive, especially for programmers not used to event-driven functional programming. This makes it harder to write good RxJava code.
- It is extremely hard to debug RxJava code, as most of the time, an event is processed by multiple threads at different points in its lifecycle. This means that you cannot follow an event end to end the way you can with imperative code.

### Example
``` java
package rxjava.examples;

import io.reactivex.rxjava3.core.*;

public class HelloWorld {
    public static void main(String[] args) {
        Observable.just("Hello world").subscribe(System.out::println);
    }
}
```

***

## [mpi4py](https://github.com/mpi4py/mpi4py) 
_prepared by Volkan Öztürk_

### Introduction 

Mpi4py is a Python package for developing MPI programs with Python. (MIMD type parallel algorithms according to Flynn's Taxonomy.) It enables to exploit multiple processors to design and run programs with Python scripts.

### Pros

- It is easy to use. Mpi4py provides simple Python interface for MPI. So, for a developer, it is easy to design parallel algorithms with Python.
- New communicators can be easily created with ```COMM_WORLD```.
- Blocking/Nonblocking and One/Two Sided communications are all supported by the package.

### Cons

- It requires a background on parallel algorithms topic to use mpi4py package comfortably.
- Communications types are not very well explained in the documentation, could have been enhanced with some examples.
- There is not any trivial debugging tool provided by the package.

### Example
``` python

# Basic code with mpi4py. Every processor prints their own rank respectively.

from mpi4py import MPI

comm = MPI.COMM_WORLD # Communicator instance
world_size = comm.Get_size() # Number of processors
rank = comm.Get_rank() # Rank of the processor

print("Hello from rank:", rank)

```


## [TensorFlow](https://github.com/kubernetes/kubernetes)
_prepared by Furkan Bülbül_

### Introduction

Tensorflow is an open-source framework developed by Google to built Machine-Learning models. Initially, it was used as an internal tool at Google. After years now, it has been open-source and many people contribute the project.

### Pros


* Repository has a great documentation about how to contribute and open an issue.
* Provides stable Python and C++ APIs, also encourages the community to develop and maintain for other languages.
* Has many [resources](https://github.com/tensorflow/tensorflow#resources) and [courses](https://github.com/tensorflow/tensorflow#cources) that are useful to learn TensorFlow. 

### Cons

* Repository has a great number of issues and pull requests, therefore tracking the community activity is challenging.
* It does not guarantee backward compatible APIs other than Python and C++.

***

## [Google Maps Services API](https://github.com/googlemaps/google-maps-services-java) 
_prepared by Muhammet Ali Topcu_

### Introduction 

In our Disaster Response Project, it is very likely that we will need to use maps. So, I decided to inspect Google Maps Services API and many other APIs, too. 

### Details

Google Maps API has many APIs such as Directions API which provides routes between places and Geocoding API that finds the location's latitude and longitude from given location string. To be able to use Google Maps Services API, we first need a Google Cloud account to get API key. With this key, it is possible that we can access Google Maps Web Services from our future server and clients. I followed the documentation from Google Maps to understand the working of some components such as Marker, Directions and how to call Maps Service API. 

Also, to easily test the API, I created a react app and used @react-google-maps/api package that I installed from npm package manager. This repository & package is good to use Google Maps with React.js but its documentation is not much explanatory. Here is the link for that package: [React Google Maps API](https://github.com/JustFly1984/react-google-maps-api)

### Example
<img src="https://user-images.githubusercontent.com/42305974/223183713-9fed7ee5-e2c9-49bf-b9a6-e0ae68e22c93.png" width="900">

***
## [Matplotlib](https://github.com/matplotlib/matplotlib)
_prepared by Çağrı Gülbeycan_
### Introduction

Matplotlib is one of the best Data Visualization libraries used in Python. Although it is a Python library, it can also be used in some other programming languages like R. It is an open-source library with more than 1200 contributors on March 2023.  

### Pros

- Matplotlib offers a wide range of options for visualizing data such as scatter plots, bar plots, histograms, heatmaps, 3-D, and more.
- It is easy to learn Matplotlib. Besides, there are many online resources on the web to learn how to use Matplotlib
- It also has a good [website](https://matplotlib.org/) to see more examples, tutorials, and additional functionalities of Matplotlib.

### Cons

- Generally, it is thought that using Matplotlib is not the ideal way of creating very complex plots. The main reason is that it requires more manual configurations compared to some other libraries such as Plotly.
- Matplotlib would probably not be the best option for creating interactive (Interactivity allows users to interact with the visualizations by performing actions like zooming, panning, hovering, selecting, and updating data in real-time.) plots for one's project.

### Example
Here is an [example](https://github.com/matplotlib/matplotlib) from the [website](https://matplotlib.org/) of Matplotlib:

``` python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()

fruits = ['apple', 'blueberry', 'cherry', 'orange']
counts = [40, 100, 30, 55]
bar_labels = ['red', 'blue', '_red', 'orange']
bar_colors = ['tab:red', 'tab:blue', 'tab:red', 'tab:orange']

ax.bar(fruits, counts, label=bar_labels, color=bar_colors)

ax.set_ylabel('fruit supply')
ax.set_title('Fruit supply by kind and color')
ax.legend(title='Fruit color')

plt.show()
```

***

## [FFmpeg](https://github.com/FFmpeg/FFmpeg) 
_prepared by Cem Sarpkaya_

### Introduction 

FFmpeg is a set of very sophisticated command-line tools for manipulating media files.

### Pros

- Easy to use. It can be used to cut a portion of a video, or apply a filter to it with just a single, short command.
- Very fast and efficient.
- Excellent documentation on their [website](https://ffmpeg.org/ffmpeg.html). It is complete and easy to navigate, with the most frequent use cases seperated.

### Cons

- I don't really have much experience with it, but it seems to me complex manipulations require a great amount of knowledge about the tool itself, and are hard to do by hand.

### Example
My favorite use case from the page https://ffmpeg.org/faq.html#How-do-I-encode-movie-to-single-pictures_003f:
```
ffmpeg -i movie.mpg movie%d.jpg
```

This command extracts (and encodes) every single frame from the file `movie.mpg`, and saves them in the same directory.

***

## [Python Telegram API](https://github.com/python-telegram-bot/python-telegram-bot)  <img src="https://user-images.githubusercontent.com/83069560/223225008-4ddc0f4c-ad2d-4e88-a66d-67aa70debd47.png" width="200" height="200" align="right">


_prepared by Harun Reşid Ergen_  

### Introduction
The TelegramBot API is a Python package used for developing bots on the Telegram messaging platform. It offers a simple yet powerful interface for creating and managing bots, as well as interacting with users through messaging.

### Pros
- Easy-to-use interface: The TelegramBot API provides a straightforward interface for developers to create Telegram bots. It offers various methods for handling messages, including text, images, and audio, making it easy to develop a wide range of bot functionalities.
- Support for various message types: The API supports various types of messages, including text, images, audio, and video, allowing developers to create bots with rich media content.
- Continuously updated: The TelegramBot API is continuously updated with new features and improvements, ensuring that developers have access to the latest tools and functionality.
- Large community: The TelegramBot API has a large and active community of developers, making it easy to find support and resources when needed.

### Cons
- Limited functionality: While the TelegramBot API offers a range of features for creating and managing bots, it might not be suitable for very complex bot functionalities. Developers might need to set up additional libraries or tools to handle more advanced features.
- Dependence on third-party libraries: Developers might need to install and set up third-party libraries or tools to handle certain features, such as database management or natural language processing.
- Potential downtime: The TelegramBot API might be subject to occasional downtime or technical issues, which can affect the reliability of bots built on the platform.

### Example
``` python
'''When the /start command is given, this basic Telegram bot responds with the message 
"I'm a bot, please talk to me!" to greet the user and initiate the conversation.'''

import logging
from telegram import Update
from telegram.ext import ApplicationBuilder, ContextTypes, CommandHandler

logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    level=logging.INFO
)

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await context.bot.send_message(chat_id=update.effective_chat.id, text="I'm a bot, please talk to me!")

if __name__ == '__main__':
    application = ApplicationBuilder().token('TOKEN').build()
    
    start_handler = CommandHandler('start', start)
    application.add_handler(start_handler)
    
    application.run_polling()
```

## [Terraform](https://github.com/hashicorp/terraform) 
_prepared by Kübra Aksu_

### Introduction 

Terraform is an open-source infrastructure as code tool that is widely used for managing cloud resources. It provides a declarative language for describing infrastructure, and a large collection of providers for different cloud platforms. Terraform enables teams to automate the provisioning and management of infrastructure, and to apply changes safely and efficiently.

### Pros

- Declarative syntax for describing infrastructure. 
- Supports multiple cloud platforms and services.
- Provides a consistent and repeatable way to manage infrastructure.
- Allows for version control and collaboration on infrastructure code.
- Provides a testing framework for infrastructure changes.


### Cons

- Steep learning curve for beginners.
- Requires a deep understanding of cloud infrastructure and services.
- May not support all features of a cloud platform or service.
- Requires careful planning and testing for complex infrastructures.
- May require additional tools or plugins for certain use cases.


### Example
``` HCL
provider "aws" {
	access_key = "ACCESS_KEY"
	secret_key = "SECRET_KEY"
	region     = "us-west-2"
		}

resource "aws_instance" "example" {
	ami           = "ami-0c55b159cbfafe1f0"
	instance_type = "t2.micro"
	key_name      = "example_key"
                }

```

### Usage

Here is an example of Terraform being used to manage AWS infrastructure:
src="https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-build"

### Socially Advantages

- Enables teams to collaborate on infrastructure code
- Allows for version control and rollback of infrastructure changes
- Encourages a consistent and repeatable approach to infrastructure management
- Facilitates testing and automation of infrastructure changes
- Improves security and compliance by reducing manual configuration and drift

### Conclusion

Terraform is a powerful infrastructure as code tool that provides a consistent and repeatable approach to managing cloud resources. While it does have a steep learning curve and may require careful planning and testing, Terraform enables teams to automate the provisioning and management of infrastructure, and to apply changes safely and efficiently. Its social advantages include collaboration, version control, consistency, testing, and improved security and compliance.
