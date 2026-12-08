# Giorgio Tuccinardi

MSc student in Engineering in Computer Science and Artificial Intelligence at Sapienza University of Rome.

## Projects

**[DECIMA](https://github.com/GiorgioTuk/ixh26_sapienza)** – A protocol that certifies the authentic origin of photos using the XRP Ledger, built as a team at the IXH26 Italian XRPL Hackathon (Bari, November 20–21, 2026), Track 1 – Advanced Cryptography for Blockchain. It combines hardware signatures from the camera sensor and the Secure Enclave, an anonymous on-chain commitment and a zero-knowledge proof (simulated in the prototype) that lets anyone verify a photo without revealing the device. Python, XRPL Testnet.

**[From Linear Classifiers to Learned Representations](https://github.com/GiorgioTuk/From-Linear-Classifiers-to-Learned-Representations)** – A study of when a classifier fails because it has not been trained well and when because its model class cannot express the right decision boundary. Logistic regression and a one-hidden-layer ReLU network are implemented from scratch in NumPy (gradients checked against finite differences) and compared with a linear SVM on three 2-D datasets (linear, xor, circles). The linear models stay at 48–50% error on xor and circles, while logistic regression on handcrafted features matches the network close to the Bayes limit; with two hidden units, the network's result on xor depends only on the initialization seed. The whole experiment is reproducible with one command and comes with a 6-page report.

**[FoodAdvisor](https://github.com/GiorgioTuk/Food-Advisor)** – A web platform to search for restaurants, book tables and write reviews, built in Ruby on Rails by a team of 4 students for the Software Architecture and Cybersecurity Lab (Sapienza, 2023/2024), and later the topic of my bachelor's thesis. With the team I worked on the mockups and the database design, and I implemented the tests with Capybara.

**[Obesity ML from scratch](https://github.com/GiorgioTuk/obesity-ml-from-scratch)** – Six machine-learning algorithms (linear regression in closed form and with gradient descent, a neural network with backpropagation, logistic regression, KNN, a decision tree) implemented from scratch with NumPy and checked against scikit-learn, on a UCI dataset about obesity levels. During the analysis I found and measured a target-leakage problem in the data that pushed accuracy up to 100%. It started as a homework for the Foundations of Artificial Intelligence course (Sapienza, 2023/2024) and was revised and extended in 2026. Python, NumPy, Jupyter.
