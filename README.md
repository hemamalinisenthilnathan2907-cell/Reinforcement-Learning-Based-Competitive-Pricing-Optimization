# Reinforcement Learning-Based Competitive Pricing Optimization

## Project Overview

This project focuses on optimizing delivery fee strategies for two competing food delivery platforms using Reinforcement Learning.

Two platforms, FoodExpress and QuickEats, compete in a simulated food delivery market. Both platforms select different delivery fees to attract customers and maximize their profits.

A Q-Learning algorithm is implemented to help both platforms learn and improve their pricing strategies through repeated interactions.

## Objectives

- Define two competing food delivery platforms.
- Identify possible delivery fee actions.
- Develop a customer demand model based on delivery fees.
- Simulate customer demand, revenue, and profit.
- Implement a Q-Learning algorithm for pricing optimization.
- Compare rewards and profits of both platforms.
- Identify the learned optimal pricing strategy.

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Reinforcement Learning
- Q-Learning

## Project Workflow

1. Define competing food delivery platforms.
2. Set delivery fee options.
3. Develop a customer demand model.
4. Create a market simulation environment.
5. Implement Q-Learning.
6. Train both competing agents.
7. Evaluate rewards and profits.
8. Compare pricing strategies.
9. Identify optimal delivery fees.

## Platforms

| Platform | Name |
|---|---|
| Platform A | FoodExpress |
| Platform B | QuickEats |

## Delivery Fee Actions

The platforms can select delivery fees from the following options:

- ₹10
- ₹20
- ₹30
- ₹40
- ₹50

## Reinforcement Learning Algorithm

Q-Learning is used to train both platforms.

The algorithm helps each platform select delivery fee actions based on the market environment and received rewards.

### Key Components

- **Agent:** FoodExpress and QuickEats
- **Environment:** Simulated food delivery market
- **State:** Competitor's previous delivery fee
- **Action:** Delivery fee selection
- **Reward:** Profit earned
- **Algorithm:** Q-Learning

## Performance Evaluation

The project evaluates the learning performance using:

- Profit comparison between platforms.
- Reward comparison.
- Delivery fee strategy analysis.
- Fixed pricing versus RL-based pricing comparison.
- Learned optimal delivery fee.

## Visualizations

The project generates the following visualizations:

- Profit Comparison Graph
- Reward Comparison Graph
- Delivery Fee Learning Graph
- Fixed Pricing vs RL-Based Pricing Graph

## Conclusion

This project demonstrates the application of Reinforcement Learning in competitive pricing optimization. The Q-Learning algorithm enables both platforms to learn pricing decisions through repeated interactions and evaluate their performance in a simulated market environment.
