* **Sigmoid:**  
   - Equation: ```f(x) = 1 / (1 + exp(-x))```
   - Derivative: ```f(x)' = f(x) * (1 - f(x))```
   - Range: (0, 1)
   - Wikipedia: [Sigmoid Function](https://en.wikipedia.org/wiki/Sigmoid_function)
   - [Graph](https://www.google.com/search?q=1%2F(1%2Bexp(-x))%2Cexp(x)%2F(exp(x)%2B1)**2%2Cfrom+10%2Cto+10)

* **ReLU:**
   - Equation: ```f(x) = max(0, x)```
   - Derivative: ```f(x)' = if f(x) > 0: 1 else: 0```
   - Range: [0, Infinity)
   - Wikipedia: [Rectifier](https://en.wikipedia.org/wiki/Rectifier_(neural_networks))
   - [Graph](https://www.google.com/search?q=log(1%2Bexp+x)%2C+1%2F(1%2Bexp(-x))+from+-10%2C+to+10) (slight approach)

* **Tanh:**
   - Equation: ```f(x) = (1 + exp(-2*x)) / (1 - exp(-2*x))```
   - Derivative: ```f(x)' = (4 * e ** (2 * x)) / (exp(2 * x) + 1) ** 2```
   - Range: (-1, 1)
   - Wikipedia: [Hyperbolic](https://en.wikipedia.org/wiki/Hyperbolic_function)
   - [Graph](https://www.google.com/search?ei=YSSHW_6hLYmHgAaUpafIBQ&q=%281+-+exp%28-2*x%29%29+%2F+%281+%2B+exp%28-2*x%29%29%2C+%284+*+e+**+%282+*+x%29%29+%2F+%28exp%282+*+x%29+%2B+1%29+**+2%2Cfrom+-10%2C+to+10&oq=%281+-+exp%28-2*x%29%29+%2F+%281+%2B+exp%28-2*x%29%29%2C+%284+*+e+**+%282+*+x%29%29+%2F+%28exp%282+*+x%29+%2B+1%29+**+2%2Cfrom+-10%2C+to+10)