## Linear Regression

### linear Model

To describe the **supervised learning** problem slightly more formally, our goal is, given a **training set**, to learn a function h: X → Y so that h(x) is a “good” predictor for the corresponding value of y. For historical reasons, this function h is called **a hypothesis**.

![linear regression](https://user-images.githubusercontent.com/45193052/80676041-79478f00-8ae8-11ea-833e-714cbca62942.PNG)
This model is called **linear regression** or this, for example, is actually linear regression **with one variable**, with the variable being x. Predicting all the prices as functions of one variable X. And another name for this model is **univariate linear regression**.

### Cost Function

#### Parameter
![cost function](https://user-images.githubusercontent.com/45193052/80679454-769c6800-8aef-11ea-8f84-2989c17c6c5e.PNG)

#### Cost Function

![cost function](https://user-images.githubusercontent.com/45193052/80681304-fb3cb580-8af2-11ea-94d4-fac24d04e88e.PNG)

We can measure the accuracy of our hypothesis function by using a cost function. 
![cost function expression](https://user-images.githubusercontent.com/45193052/80681364-232c1900-8af3-11ea-85f6-04457b61b3ee.PNG)

This function is otherwise called the **"Squared error function"**, or **"Mean squared error"**. The mean is halved 1/2 as a convenience for the computation of the gradient descent, as the **derivative term of the square function will cancel out the 1/2 term**. 

It turns out that these **squared error cost function** is a reasonable choice and works well for problems **for most regression programs**.

#### Cost Function - Intuition 
![cost function intuition](https://user-images.githubusercontent.com/45193052/80682732-a0588d80-8af5-11ea-814b-7fa6cadb3d66.png)
![cost function plot](https://user-images.githubusercontent.com/45193052/80683254-85d2e400-8af6-11ea-9f79-a6c787a8509d.png)
![best fitting](https://user-images.githubusercontent.com/45193052/80683602-10b3de80-8af7-11ea-8913-d2a3c6fa5ada.png)

### Gradient Descent
![gradient descent](https://user-images.githubusercontent.com/45193052/80685407-c122e200-8af9-11ea-9d87-5d73d81724b9.png)
#### The Derivertive
![grdient descent intuition](https://user-images.githubusercontent.com/45193052/80689590-24b00e00-8b00-11ea-8368-828dbc0b10d0.png)
![text](https://user-images.githubusercontent.com/45193052/80691187-7d80a600-8b02-11ea-83f5-48f2148e37ef.PNG)
#### The Learning Rate
![learning rate](https://user-images.githubusercontent.com/45193052/80690199-0860a100-8b01-11ea-85eb-2b265416bf6f.PNG)
#### The Local Minimum
![local minimum](https://user-images.githubusercontent.com/45193052/80690967-237fe080-8b02-11ea-95c9-ac6e39da7fb5.png)
#### The Smaller Step
![gradient descent smaller step](https://user-images.githubusercontent.com/45193052/80690582-98064f80-8b01-11ea-860e-39b0e57c01af.png)

### The Gradient Descent for Linear Regression
![linear regression partial derivative](https://user-images.githubusercontent.com/45193052/80693019-fe40a180-8b04-11ea-8733-c8951cf57f5f.png)

### "Batch" Gradient Descent
![batch Gradient Descent](https://user-images.githubusercontent.com/45193052/80694941-c555fc00-8b07-11ea-8f85-3b44313b7e33.PNG)

