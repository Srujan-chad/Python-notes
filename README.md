# Experiment 1: Manage Data frames using Numpy
import numpy as np
arr = np.array([1, 2, 3])
print(arr)
arr = np.array([[1, 2, 3],
                [4, 5, 6]])
print(arr)
arr = np.array((1, 3, 2))
print(arr)

import numpy as np
a = np.array([[1, 2],
                [3, 4]])
b = np.array([[4, 3],
                [2, 1]])
print ("Adding 1 to every element:", a + 1)
print ("\nSubtracting 2 from each element:", b - 2)
print ("\nSum of all array elements: ", a.sum())
print ("\nArray sum:\n", a + b)

import numpy as np
x = np.array([1, 2])
print(x.dtype)
x = np.array([1.0, 2.0])
print(x.dtype)
x = np.array([1, 2], dtype = np.int64)
print(x.dtype)

import numpy as np
arr1 = np.array([[4, 7], [2, 6]],
                 dtype = np.float64)
arr2 = np.array([[3, 6], [2, 8]],
                 dtype = np.float64)
Sum = np.add(arr1, arr2)
print(Sum)
Sum1 = np.sum(arr1)
print(Sum1)
Sqrt = np.sqrt(arr1)
print(Sqrt)
Trans_arr = arr1.T
print(Trans_arr)


# Experiment 2: Analyse structured data sets using Scipy
import numpy as np
import scipy as sp
from scipy import constants
print(constants.pi)

from scipy import constants
print(constants.tera)
print(constants.giga)
print(constants.mega)
print(constants.kilo)
print(constants.hecto)
print(constants.deka)
print(constants.deci)
print(constants.centi)
print(constants.milli)
print(constants.micro)
print(constants.nano)
print(constants.pico)
print(constants.femto)
print(constants.atto)
print(constants.zepto)
print(constants.kibi)
print(constants.mebi)
print(constants.gibi)
print(constants.tebi)
print(constants.gram)
print(constants.metric_ton)
print(constants.degree)
print(constants.arcmin)
print(constants.arcminute)
print(constants.arcsec)
print(constants.arcsecond)
print(constants.minute)
print(constants.hour)
print(constants.day)
print(constants.week)
print(constants.year)

from scipy.optimize import root
from numpy import cos
def eqn(x):
    return x + cos(x)
myroot = root(eqn, 0)
print(myroot.x)

import numpy as np
from scipy.sparse import csr_matrix
arr = np.array([0, 0, 0, 0, 0, 1, 1, 0, 2])
print(csr_matrix(arr))

import numpy as np
from scipy.sparse import csr_matrix
arr = np.array([[0, 0, 0], [0, 0, 1], [1, 0, 2]])
print(csr_matrix(arr).data)

import numpy as np
from scipy.sparse import csr_matrix
arr = np.array([[0, 0, 0], [0, 0, 1], [1, 0, 2]])
print(csr_matrix(arr).count_nonzero())

import numpy as np
from scipy.sparse import csr_matrix
arr = np.array([[0, 0, 0], [0, 0, 1], [1, 0, 2]])
mat = csr_matrix(arr)
mat.eliminate_zeros()
print(mat)

from scipy.spatial.distance import euclidean
p1 = (1, 0)
p2 = (10, 2)
res = euclidean(p1, p2)
print(res)

from scipy.spatial.distance import cityblock
p1 = (1, 0)
p2 = (10, 2)
res = cityblock(p1, p2)
print(res)

from scipy.spatial.distance import hamming
p1 = (True, False, True)
p2 = (False, True, True)
res = hamming(p1, p2)
print(res)

from scipy.interpolate import interp1d
import numpy as np
xs = np.arange(10)
ys = 2*xs + 1
interp_func = interp1d(xs, ys)
newarr = interp_func(np.arange(2.1, 3, 0.1))
print(newarr)


# Experiment 3: Data handling using Pandas
import pandas as pd
import numpy as np
arr=np.array([10,15,18,22])
s = pd.Series(arr)
print(s)

import pandas as pd
import numpy as np
arr=np.array(['a','b','c','d'])
s=pd.Series(arr, index=['first','second','third','fourth'])
print(s)

import pandas as pd
s = pd.Series(50, index=[0, 1, 2, 3, 4])
print(s)

import pandas as pd
d = {'Name': 'Hardik', 'Iplteam': 'MI', 'Runs': 1500}
s = pd.Series(d)
print(s)

import pandas as pd
s1 = pd.Series([1, 2, 3, 4, 5], index=['a', 'b', 'c', 'd', 'e'])
s2 = pd.Series([10, 20, 30, 40, 50], index=['a', 'b', 'c', 'd', 'e'])
s3 = pd.Series([5, 14, 23, 32], index=['a', 'b', 'c', 'd'])
print('To Add Series1 & Series2')
print('---------------------------------------------')
print(s1 + s2)
print('To Add Series2 & Series3')
print('---------------------------------------------')
print(s2 + s3)
print('To Add Series2 & Series3 and Filled Non Matching Index with 0')
print('---------------------------------------------')
print(s2.add(s3, fill_value=0))

import pandas as pd
s = pd.Series([1, 2, 3, 4, 5])
print('To Multiply all values in a Series by 2')
print('---------------------------------------------')
print(s * 2)
print('To Find the Square of all the values in a Series')
print('---------------------------------------------')
print(s ** 2)
print('To print all the values in a Series that are greater than 2')
print('---------------------------------------------')
print(s[s > 2])

import pandas as pd
import numpy as np
arr = np.array([10, 15, 18, 22, 55, 77])
s = pd.Series(arr)
print(s)
print(s.loc[:2])
print(s.loc[3:4])
print(s.loc[2:3])

import pandas as pd
import numpy as np
arr = np.array([10, 15, 18, 22, 55, 77])
s = pd.Series(arr)
print(s)
print(s.iloc[:2])
print(s.iloc[3:4])
s.iloc[2:3]

import pandas as pd
import numpy as np
arr = np.array([10, 15, 18, 22, 55, 77])
s = pd.Series(arr)
print(s)
print(s[1])
print('\n')
print(s[3:4])
s[:3]

import pandas as pd
s = pd.Series(['a','b','c','d'])
df=pd.DataFrame(s)
print(df)

import pandas as pd
name = pd.Series(['Hardik', 'Virat'])
team = pd.Series(['MI', 'RCB'])
dic = {'Name': name, 'Team': team}
df = pd.DataFrame(dic)
print(df)

import pandas as pd
l = [
    {'Name': 'Sachin', 'SirName': 'Bhardwaj'},
    {'Name': 'Vinod', 'SirName': 'Verma'},
    {'Name': 'Rajesh', 'SirName': 'Mishra'}
]
df1 = pd.DataFrame(l)
print(df1)

import pandas as pd
l = [
    {'Name': 'Sachin', 'SirName': 'Bhardwaj'},
    {'Name': 'Vinod', 'SirName': 'Verma'}
]
df1 = pd.DataFrame(l)
print(df1)
for(row_index, row_value) in df1.iterrows():
    print('\n Row index is ::', row_index)
    print('Row Value is::')
    print(row_value)

import pandas as pd
l = [
    {'Name': 'Sachin', 'SirName': 'Bhardwaj'},
    {'Name': 'Vinod', 'SirName': 'Verma'}
]
df1 = pd.DataFrame(l)
print(df1)
for(col_name, col_value) in df1.items():
    print('\n')
    print('Column Name is ::', col_name)
    print('Column Values are::')
    print(col_value)

import pandas as pd
empdata = {
    'empid': [101, 102, 103, 104, 105, 106],
    'ename': ['Sachin', 'Vinod', 'Lakhbir', 'Anil', 'Devinder', 'UmaSelvi'],
    'Doj': ['12-01-2012', '15-01-2012', '05-09-2007', '17-01-2012', '05-09-2007', '16-01-2012']
}
df = pd.DataFrame(empdata)
print(df)
print(df.empid)
print(df['empid'])
print(df[['empid','ename']])

import pandas as pd
s = pd.Series([10,15,18,22])
df=pd.DataFrame(s)
df.columns=['List1']
df['List2']=20
df['List3']=df['List1']+df['List2']
print(df)
del df['List3']
print(df)
df.pop('List2')
print(df)

import pandas as pd
s= pd.Series([10,20,30,40])
df=pd.DataFrame(s)
df.columns=['List1']
df['List2']=40
df1=df.drop('List2',axis=1)
df2=df.drop(index=[2,3],axis=0)
print(df)
print(" After deletion::")
print(df1)
print (" After row deletion::")
print(df2)


# Experiment 4: Data Visualization using Matplotlib
import matplotlib.pyplot as plt
x = [10, 20, 30, 40]
y = [20, 25, 35, 55]
plt.plot(x, y, color='green', linewidth=3, marker='o', markersize=15, linestyle='--')
plt.title("Customizing Line Chart")
plt.ylabel('Y-Axis')
plt.xlabel('X-Axis')
plt.show()

import matplotlib.pyplot as plt
x = ['Thur', 'Fri', 'Sat', 'Sun']
y = [170, 120, 250, 190]
plt.bar(x, y, color='green', edgecolor='black', linewidth=2)
plt.title("Customizing Bar Chart")
plt.xlabel("Day")
plt.ylabel("Total Bill")
plt.show()

import matplotlib.pyplot as plt
x = [7, 8, 9, 10, 10, 12, 12, 12, 13, 14, 14, 15, 16, 16, 17,
    18, 18, 19, 20, 20, 21, 22, 23, 24, 25, 25, 26, 28, 30,
    32, 35, 36, 38, 40, 42, 44, 48, 50]
plt.hist(x, bins=10, color='green', edgecolor='blue', linestyle='--', alpha=0.5)
plt.title("Customizing Histogram Plot")
plt.xlabel("Total Bill")
plt.ylabel("Frequency")
plt.show()

import matplotlib.pyplot as plt
x = ['Thur', 'Fri', 'Sat', 'Sun', 'Thur', 'Fri', 'Sat', 'Sun']
y = [170, 120, 250, 190, 180, 130, 260, 200]
size = [2, 3, 4, 2, 3, 2, 4, 3]
bill = [170, 120, 250, 190, 180, 130, 260, 200]
plt.scatter(x, y, c=size, s=bill, marker='D', alpha=0.5)
plt.title("Customizing Scatter Plot")
plt.xlabel("Day")
plt.ylabel("Total Bill")
plt.show()

import matplotlib.pyplot as plt
import pandas as pd
cars = ['AUDI', 'BMW', 'FORD', 'TESLA', 'JAGUAR']
data = [23, 13, 35, 15, 12]
explode = [0.1, 0.5, 0, 0, 0]
colors = ("orange", "cyan", "yellow", "grey", "green")
plt.pie(data, labels=cars, explode=explode, autopct='%1.2f%%',
        colors=colors, shadow=True)
plt.show()

import matplotlib.pyplot as plt
from matplotlib.figure import Figure
x = [10, 20, 30, 40]
y = [20, 25, 35, 55]
fig = plt.figure(figsize=(10, 4))
ax1 = fig.add_axes([0.1, 0.1, 0.35, 0.8])
ax2 = fig.add_axes([0.55, 0.1, 0.35, 0.8])
ax1.plot(x, y)
ax2.plot(y, x)
plt.show()

import matplotlib.pyplot as plt
x = [10, 20, 30, 40]
y = [20, 25, 35, 55]
axes1 = plt.subplot2grid(
    (7, 1), (0, 0), rowspan=2, colspan=1
)
axes2 = plt.subplot2grid(
    (7, 1), (2, 0), rowspan=2, colspan=1
)
axes1.plot(x, y)
axes2.plot(y, x)
plt.show()

import matplotlib.pyplot as plt
year = ['2010', '2002', '2004', '2006', '2008']
production = [25, 15, 35, 30, 10]
plt.bar(year, production)
plt.savefig("output.jpg")
plt.savefig("output1", facecolor='y', bbox_inches="tight", pad_inches=0.3, transparent=True)


# Experiment 5: Implementation of KNN algorithm
import numpy as np
from scipy.stats import mode
from sklearn.model_selection import train_test_split
import pandas as pd
class KNNClassifier:
    def __init__(self, k=3):
        self.k = k
    def fit(self, X, y):
        self.X_train = X
        self.y_train = y
    def predict(self, X):
        predictions = []
        for x in X:
            distances = [np.sqrt(np.sum((x - self.X_train[i])**2)) for i in range(len(self.X_train))]
            k_indices = np.argsort(distances)[:self.k]
            k_nearest_labels = [self.y_train[i] for i in k_indices]
            predictions.append(mode(k_nearest_labels)[0])
        return np.array(predictions)
from sklearn.datasets import load_iris
iris = load_iris()
X_train, X_test, y_train, y_test = train_test_split(iris.data, iris.target, test_size=0.2,
random_state=42)
knn = KNNClassifier(k=3)
knn.fit(X_train, y_train)
preds = knn.predict(X_test)
print("Predictions:", preds)


# Experiment 6: Perform the linear regression
import numpy as np
from sklearn.datasets import make_regression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error, r2_score
import matplotlib.pyplot as plt
class LinearRegression:
    def __init__(self, lr=0.01, n_iters=1000):
        self.lr = lr
        self.n_iters = n_iters
        self.weights = None
        self.bias = None
    def fit(self, X, y):
        n_samples, n_features = X.shape
        self.weights = np.zeros(n_features)
        self.bias = 0
        for _ in range(self.n_iters):
            y_pred = np.dot(X, self.weights) + self.bias
            dw = (1 / n_samples) * np.dot(X.T, (y_pred - y))
            db = (1 / n_samples) * np.sum(y_pred - y)
            self.weights -= self.lr * dw
            self.bias -= self.lr * db
        return self
    def predict(self, X):
        return np.dot(X, self.weights) + self.bias
X, y = make_regression(n_samples=100, n_features=1, noise=10, random_state=42)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
model = LinearRegression(lr=0.01, n_iters=1000)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
print("Weights:", model.weights[0].round(2))
print("Bias:", model.bias.round(2))
print("R² Score:", round(r2_score(y_test, y_pred), 3))
print("MSE:", round(mean_squared_error(y_test, y_pred), 2))


# Experiment 7: Implementation of SVM
import numpy as np
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
class SVM:
    def __init__(self, learning_rate=0.001, lambda_param=0.01, n_iters=1000):
        self.lr = learning_rate
        self.lambda_param = lambda_param
        self.n_iters = n_iters
        self.w = None
        self.b = None
    def fit(self, X, y):
        n_samples, n_features = X.shape
        y_ = np.where(y <= 0, -1, 1)
        self.w = np.zeros(n_features)
        self.b = 0
        for _ in range(self.n_iters):
            for idx, x_i in enumerate(X):
                condition = y_[idx] * (np.dot(x_i, self.w) - self.b) >= 1
                if condition:
                    self.w -= self.lr * (2 * self.lambda_param * self.w)
                else:
                    self.w -= self.lr * (2 * self.lambda_param * self.w - np.dot(x_i, y_[idx]))
                    self.b -= self.lr * y_[idx]
    def predict(self, X):
        approx = np.dot(X, self.w) - self.b
        return np.sign(approx)
data = load_iris()
X = data.data[:100, :2]
y = data.target[:100]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
svm = SVM(learning_rate=0.001, lambda_param=0.01, n_iters=1000)
svm.fit(X_train, y_train)
y_pred = svm.predict(X_test)
print("Predictions:", y_pred)
print("Accuracy:", (y_pred == np.where(y_test <= 0, -1, 1)).mean())


# Experiment 8: Perform the logistic regression
import numpy as np
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
class LogisticRegression:
    def __init__(self, learning_rate=0.01, n_iters=1000):
        self.lr = learning_rate
        self.n_iters = n_iters
        self.weights = None
        self.bias = None
    def sigmoid(self, z):
        return 1 / (1 + np.exp(-np.clip(z, -250, 250)))
    def fit(self, X, y):
        n_samples, n_features = X.shape
        self.weights = np.zeros(n_features)
        self.bias = 0
        for _ in range(self.n_iters):
            linear_model = np.dot(X, self.weights) + self.bias
            y_predicted = self.sigmoid(linear_model)
            dw = (1 / n_samples) * np.dot(X.T, (y_predicted - y))
            db = (1 / n_samples) * np.sum(y_predicted - y)
            self.weights -= self.lr * dw
            self.bias -= self.lr * db
    def predict(self, X):
        linear_model = np.dot(X, self.weights) + self.bias
        y_predicted = self.sigmoid(linear_model)
        return (y_predicted >= 0.5).astype(int)
data = load_breast_cancer()
X_train, X_test, y_train, y_test = train_test_split(
    data.data, data.target, test_size=0.2, random_state=42
)
model = LogisticRegression(learning_rate=0.01, n_iters=1000)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.3f}")
print("Sample predictions:", y_pred[:10])


# Experiment 10: Analyze the back propagation algorithm
import numpy as np
class NeuralNetwork:
    def __init__(self):
        self.W1 = np.random.randn(4, 2) * 0.1
        self.b1 = np.zeros((4, 1))
        self.W2 = np.random.randn(1, 4) * 0.1
        self.b2 = np.zeros((1, 1))
    def sigmoid(self, z):
        return 1 / (1 + np.exp(-np.clip(z, -250, 250)))
    def sigmoid_deriv(self, z):
        s = self.sigmoid(z)
        return s * (1 - s)
    def forward(self, X):
        self.z1 = np.dot(self.W1, X) + self.b1
        self.a1 = self.sigmoid(self.z1)
        self.z2 = np.dot(self.W2, self.a1) + self.b2
        self.a2 = self.sigmoid(self.z2)
        return self.a2
    def backward(self, X, y, output, learning_rate=1.0):
        m = X.shape[1]
        dz2 = output - y
        dW2 = (1/m) * np.dot(dz2, self.a1.T)
        db2 = (1/m) * np.sum(dz2, axis=1, keepdims=True)
        da1 = np.dot(self.W2.T, dz2)
        dz1 = da1 * self.sigmoid_deriv(self.z1)
        dW1 = (1/m) * np.dot(dz1, X.T)
        db1 = (1/m) * np.sum(dz1, axis=1, keepdims=True)
        self.W2 -= learning_rate * dW2
        self.b2 -= learning_rate * db2
        self.W1 -= learning_rate * dW1
        self.b1 -= learning_rate * db1
    def train(self, X, y, epochs=10000):
        for epoch in range(epochs):
            output = self.forward(X)
            self.backward(X, y, output)
            if epoch % 2000 == 0:
                loss = np.mean((y - output) ** 2)
                print(f"Epoch {epoch}, Loss: {loss:.4f}")
X = np.array([[0,0], [0,1], [1,0], [1,1]]).T
y = np.array([[0], [1], [1], [0]]).T
nn = NeuralNetwork()
nn.train(X, y)
print("\nPredictions:")
print(nn.forward(X))


# Experiment 11: Perform NLP based spam detection
import pandas as pd
import numpy as np
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score
import re
data = {
    'message': [
         'Hey, how are you doing today?',
         'Ok lar... Joking wif u oni...',
         "U dun say so early hor... U c already then say...",
         'Free entry in 2 wkly comp to win FA Cup final tkts 21st May 2005',
         'WINNER!! As a valued network customer you have been selected to receivea £900 prize reward!',
         "Congrats! 1 year special cinema pass for 2 is yours. call 09061209465 now!",
         "Claim your £5000 prize! Call now to claim your reward!",
         "I'm in town now. Can we meet?",
         "Double mins and 1000 txts on all networks! Unlimited calls. Call free now!",
         "Urgent! We are trying to contact you. Today is your last chance to win!"
    ],
    'label': [0, 0, 0, 1, 1, 1, 1, 0, 1, 1]
}
df = pd.DataFrame(data)
def preprocess_text(text):
    text = text.lower()
    text = re.sub(r'[^a-zA-Z\s]', '', text)
    return text
df['clean_message'] = df['message'].apply(preprocess_text)
X = df['clean_message']
y = df['label']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)
vectorizer = TfidfVectorizer(max_features=1000, stop_words='english')
X_train_tfidf = vectorizer.fit_transform(X_train)
X_test_tfidf = vectorizer.transform(X_test)
model = LogisticRegression()
model.fit(X_train_tfidf, y_train)
y_pred = model.predict(X_test_tfidf)
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.2f}")
print("\nTest Results:")
for i, (actual, pred) in enumerate(zip(y_test, y_pred)):
    status = "SPAM" if pred == 1 else "HAM"
    print(f"Message: {X_test.iloc[i]} -> Predicted: {status}")
new_messages = [
    "Hey buddy, want to grab lunch today?",
    "FREE iPhone 15! Click here to claim NOW!!!",
    "Your account needs urgent verification!"
]
print("\nNew Messages Test:")
new_messages_clean = [preprocess_text(msg) for msg in new_messages]
new_tfidf = vectorizer.transform(new_messages_clean)
new_predictions = model.predict(new_tfidf)
for msg, pred in zip(new_messages, new_predictions):
    status = "SPAM" if pred == 1 else "HAM"
    print(f"'{msg}' -> {status}")
