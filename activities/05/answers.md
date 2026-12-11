# Ask, Verify, Teach: Deep RL
Pair number: ·  Partner 1: (Yusuf Ali Macalangan, 2022-0138, Claude) ·  Partner 2: (Ajman Mocsana, 2022-1014, Gemini):

## Warm-up (each partner, before comparing)
- Partner 1: W1 … W2 … W3 …

- Partner 2: 
    - **W1.** In supervised learning someone gives you the right answer. What does a reinforcement learning agent get instead?
        - *Answer:* Reinforcement learning gets a reward from which it can use to evaluate whether its actions were good or bad.  

    - **W2.** An agent can get +2 now or +10 nine steps later. Guess the discount factor γ at which it stops waiting for the +10: γ ≈ ____
        - *Answer:* Y would be approximately 1 
        
    - **W3.** In a 3×3 grid where every move has a 10% chance to slip, would you rather walk next to a cliff or take a longer path through the middle? Why?
        - *Answer:* I would not take the 10% chance of slipping of even though it seems lower. I would preferrable go to the longer path which ensures my safety. 

## Station A (Partner 1)
Explore: 
- A1 The robot reached the first trophy at 7 episodes. It reached the trophy in 10 of the last 10 in 31 episodes. Lastly, it took it 18 steps to reach the final route. 
- A2 (S₀, A₀, R₁, S₁, A₁, R₂, S₂, A₂, R₃, S₃, A₃, R₄, S₄, A₄, R₅, S₅) and the total reward is 16. 
- A3 At γ ≈ 0.836 is where the agent switches from *Feast later* to *Snack now*. At γ = 0.8, G(snack) is 2.00 and G(feast) is 1.34 while at γ = 0.9, G(snack) is 2.00 and G(feast) is 3.87.

Verify: (each checkable AI answer, ✅/❌ and why)
- ✅ verified - Check the G₀ calculation term by term with a calculator. Answer: The answer produced by AI is correct and verifiable via calculator.
- ✅ verified - Check the γ analogy against slide 8. Answer: The example given by AI was about money though it can be analogoues to the one in the slide. 
- ✅ verified - Is the slide 5 robot’s behaviour consistent with what the AI said about trial and error? Answer: Yes, RL is essentially a trial and error with long-term memory and a way to look ahead.

Summary (3 bullets):
- Reinforcement Learning is essentially an agent that interacts with the environment in a sequential decision-making loop, earning rewards based on its actions.
- Markov Property is essentially states the future state of a system mainly depends on its current state rather than past events.
- The discount factor determines how much future rewards are worth compared to immediate rewards.

Quiz question for Partner 2 (answer at the bottom of this file): What would the reward value for R5 on slide 6?

## Station B (Partner 2)
**Explore**
- **B1.** Slide 11: with the **deterministic** policy, sample 100 actions. Then switch to **stochastic** with π(Right∣s₅) = 0.7 and sample 100 **twice**. Record the counts each time.
    - *Answer:*  In a deterministic policy, the action of an agent always led to right, because of the deterministic nature of the said policy. However, the stochastic policy showed that when the π(Right∣s₅) is set to 0.7, the 1st trial showed that 74 samples went right, and 26 samples went up. On the 2nd trial, 78 samples went right, and then the rest of the 22 samples went up. 

- **B2.** Slide 11: set π(Right∣s₅) to 0.5, then to 1.0. What happens to the arrows on the grid?
     - *Answer:* Instead of the agent having two possible directions when π(Right∣s₅) = 0.5, it will merge into one arrow after setting the value of π(Right∣s₅) to 1. 

- **B3.** Slide 12: in the maze picture, every step costs −1. What is the value of the cell right next to the trophy? Of the cell where the agent starts? What does a value of −8 mean in steps?
    - *Answer:* The cell value next to the trophy is -1, while the value of the cell where the agent starts is -7. This serves as a value function that helps the agent learn whether the steps it takes result in a lower loss (better) or a higher loss (worse). Therefore, if a cell has a value of -8, the agent will recognize this and try to find a better-valued cell to move to.

**Verify** 
- Compare the AI’s “how many will be Right?” answer with your counts from B1. Does the AI say *exactly* 70, or *about* 70? Which is correct, and why? 
    - *Answer:* ❌The AI was not able to predict the stochastic run with 100 samples in which it predicted 70 to 30 compared to the actual 74 & 26 to the first trial, and 78 and 22 on the second trial. The second run with 800 samples was wrong as well. Its answer were close but still were not able to get the exact number. 

- Check its model-based/model-free answer against slide 13’s definitions.
    - *Answer:* ❓ The AI was able to provide clear definition of the models. However, it lacked the mathematical notations used to represent those RL models. 

**Summary**
- Deterministic policies always pick one fixed action, while stochastic policies split probabilities across options—causing actual runs to hover around the expected average (e.g., 74 and 70 instead of strictly 70) due to randomness.

- When every step carries a penalty, state values reflect distance from the goal, helping the agent distinguish optimal routes from costly dead ends.

- Unlike state values ($V$), which require knowing how actions lead to next tiles, action values ($Q$) directly score each move, allowing the agent to make optimal decisions blindly without knowing the environment's rules.

**Quiz question for Partner 2 (answer at the bottom of this file):**
- What type of model is used on the maze in slide 5? (From Agent Components slide 13)

## Station C (Partner 1)
Explore: 
- A1 When put to s₈, the agent was able to go to the intended tile 91 times out of 100. When put on s₃, the average reward is -0.90, this is because the agent is at the corner of the 3x3 tiles so when prompted to go right 100 times, it's highly likely that it will hit the wall, thereby getting a negative reward.
- A2 The action values for s₈ are (9.00, 0.50, 0.50, -0.57).
- A3 With γ = 0.9, slip 10%, V(s₁) =  6.96, V(s₅) = 8.68, and V(s₈) = 9.78. When s₆ is ticked as a cliff, V(s₃) is 4.67.

Verify: (each checkable AI answer, ✅/❌ and why)
- ✅ verified - Compare all four Q values with your C2 numbers. Reason: The Q values generated by the AI (0.9, 0.5, 0.5, −0.567) is similar to the actual values from the slide deck (9.00, 0.50, 0.50, -0.57).
- ✅ verified - Compare the cliff explanation with what you saw in C3.
- ❌ wrong - Look at Q(s₃, Down) on slide 19 with the cliff on (click s₃). Is it what the AI predicted? Reason: The actual value of -8.370 is different from what the AI predicted value of -9.00.

Summary (3 bullets):
- The safest route isn't always the shortest.
- The agent learns by selecting the action that maximizes immediate reward plus discounted future rewards.
- Value iteration repeatedly updates the state values until they converge. The best move in each square then becomes a simple lookup table, the policy.

Quiz question for Partner 2 (answer at the bottom of this file): what is the value for q(s3, left) with the cliff on s6 (click s₃) on slide 19?


## Station D (Partner 2)
**Explore**

- **D1.** Slide 22: press Show the greedy action per state. Write the greedy policy. Which state is a tie?
    - *Answer:* The greedy policy displays `Greedy policy: s₁ → Left · s₂ → Right · s₃ → tie (either) · s₄ → Left`. The third state apparently shows a tie wherein both action has a Q-value of `0.0`.

- **D2.** Slide 23: set the grid side to 100 and record the number of Q-values. Set the screen pixels to 84 × 84 and record the number of possible states.
    - *Answer:* On a setup where `grid size = 100` and the `screen pixels = 84 × 84`

- **D3.** Slide 24: step through the actor and critic. Which network outputs a single number, and which outputs a probability for each action?
    - *Answer:* Value network is the one responsible for outputting a single number used for evaluating an actor's performance. Policy network on the other hand outputs a probability of taking a certain action `A` while taking the state `S` as an input to maximize the expected return. 

- **D4.** Slide 27: highlight Actor-Critic. Which algorithms light up?
    - *Answer:* The `PPO`, `DDPG`, and `SAC` algorithms lit up together under Actor-Critic. 

## Teach-backs
For each station: the claim the listener checked, slide, ✅/❌, listener's initials; the quiz answer and whether it was right.

## Catch the AI
Prompt: · What the AI said: · Why it's wrong (slide and numbers):

## Exit ticket (each partner alone, no AI)
Partner 1: E1 … E2 … E3 … E4 …
Partner 2: E1 … E2 … E3 … E4 …

## Quiz answers