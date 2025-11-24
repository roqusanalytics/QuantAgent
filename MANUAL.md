# QuantAgent - Man Page Summary

## NAME

**QuantAgent** - Multi-Agent LLM-Powered Quantitative Trading Analysis System

## SYNOPSIS

```
python web_interface.py          # Start web interface (Flask server on port 5000)
```

Or use as Python library:

```python
from trading_graph import TradingGraph

graph = TradingGraph()
result = graph.graph.invoke(state)
```

## DESCRIPTION

**QuantAgent** is a sophisticated artificial intelligence-powered quantitative trading analysis platform that combines Large Language Models (LLMs) with technical analysis to generate data-driven trading recommendations. The system uses a multi-agent architecture where specialized AI agents collaborate to analyze market conditions from multiple perspectives and synthesize a final trading decision.

The application processes real-time market data through four specialized agent nodes organized in a computational pipeline:

1. **Indicator Agent** - Computes and interprets technical indicators
2. **Pattern Agent** - Recognizes candlestick patterns and chart formations
3. **Trend Agent** - Analyzes trendlines, support/resistance levels
4. **Decision Agent** - Synthesizes all analysis into final trade recommendations

This research system is based on the academic paper "QuantAgent: Quantum-inspired Multi-Agent Reinforcement Learning for High-Frequency Trading" from leading universities (Stony Brook, CMU, Yale, UBC, Fudan).

## ARCHITECTURE

### Multi-Agent Workflow

The system implements a LangGraph-based directed acyclic workflow:

```
Market Data (Yahoo Finance)
    ↓
OHLCV Data Extraction
    ↓
┌──────────────────────────────────┐
│ Indicator Agent                  │
│ - RSI (Relative Strength Index)  │
│ - MACD (Trend Momentum)          │
│ - Stochastic Oscillator          │
│ - ROC (Rate of Change)           │
│ - Williams %R                    │
└──────────────────────────────────┘
    ↓
┌──────────────────────────────────┐
│ Pattern Agent                    │
│ - Head & Shoulders               │
│ - Triangles                      │
│ - Flags & Wedges                 │
│ - Reversals & Continuations      │
│ - Chart Pattern Recognition      │
└──────────────────────────────────┘
    ↓
┌──────────────────────────────────┐
│ Trend Agent                      │
│ - Support/Resistance Levels      │
│ - Trendline Analysis             │
│ - Channel Identification         │
│ - Trend Direction & Strength     │
└──────────────────────────────────┘
    ↓
┌──────────────────────────────────┐
│ Decision Agent                   │
│ - Synthesis of all analyses      │
│ - Trade Direction (LONG/SHORT)   │
│ - Entry/Exit Points              │
│ - Stop-Loss Levels               │
│ - Risk/Reward Assessment         │
└──────────────────────────────────┘
    ↓
Final Trade Recommendation
```

## CORE COMPONENTS

### 1. **Indicator Agent** (`indicator_agent.py`)

Computes five classical technical indicators on candlestick (K-line) data:

- **RSI (Relative Strength Index)**: Identifies momentum extremes and overbought/oversold conditions
- **MACD (Moving Average Convergence Divergence)**: Analyzes trend dynamics and momentum shifts
- **Stochastic Oscillator**: Detects price extremes within trading ranges
- **ROC (Rate of Change)**: Measures velocity of price movement
- **Williams %R**: Identifies cyclical overbought/oversold conditions

Output: Quantitative interpretation of each indicator with trading signals

### 2. **Pattern Agent** (`pattern_agent.py`)

Recognizes and analyzes 12+ classical candlestick chart patterns:

**Reversal Patterns**: Inverse Head & Shoulders, Double Bottom, Rounded Bottom, Triple Bottom, V-Shape
**Continuation Patterns**: Ascending/Descending Triangles, Bullish/Bearish Flags, Falling/Rising Wedges
**Other Formations**: Rectangles, Island Reversals

Process:
1. Generates candlestick chart visualization
2. Analyzes price patterns using vision-capable LLM
3. Identifies pattern formations and validates breakout signals
4. Provides confidence assessment and price targets

### 3. **Trend Agent** (`trend_agent.py`)

Analyzes market structure and directional movement:

- **Trendline Identification**: Connects major highs/lows to establish trend direction
- **Support/Resistance Detection**: Identifies key price levels where reversals occur
- **Channel Analysis**: Draws parallel lines to quantify consolidation/trending behavior
- **Slope Measurement**: Quantifies trend strength and consolidation angles
- **Market Structure**: Higher-highs/higher-lows (uptrend) vs lower-lows/lower-highs (downtrend)

Output: Visual chart with annotated trendlines and level quantification

### 4. **Decision Agent** (`decision_agent.py`)

Synthesizes outputs from all three agents into actionable trading decisions:

**Generates**:
- Trade Direction: **LONG** (buy) or **SHORT** (sell)
- Entry Point: Optimal price to enter trade
- Exit Point: Target price to exit with profit
- Stop-Loss: Risk management level
- Risk/Reward Ratio: Quantitative trade quality metric
- Rationale: Reasoning grounded in agent findings

**Methodology**: Weighted synthesis of indicator signals, pattern reliability, trend strength

## TECHNICAL STACK

### AI & LLM Frameworks
- **LangChain**: Unified LLM interface and orchestration
- **LangGraph**: Multi-agent workflow management and state coordination
- **OpenAI**: GPT-4o vision model for chart analysis
- **Anthropic Claude**: High-reasoning capability LLM
- **Alibaba Qwen**: Alternative LLM provider support

### Financial Data & Analysis
- **yfinance**: Real-time OHLCV market data from Yahoo Finance
- **TA-Lib**: Technical analysis library (RSI, MACD, Stochastic, ROC)
- **pandas**: Data manipulation and time series handling
- **numpy**: Numerical computations
- **scipy**: Scientific computing functions

### Visualization & Charting
- **mplfinance**: Professional financial candlestick charts
- **matplotlib**: General plotting and annotations
- **Pillow**: Image processing and manipulation

### Web Framework
- **Flask**: REST API and web application server
- **Jinja2**: HTML templating

## FEATURES

### Web Interface
- **Asset Selection**: SPX, BTC, GC, NQ, CL, ES, DJI, QQQ, VIX, DXY, AAPL, TSLA, and custom symbols
- **Timeframe Selection**: 1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w, 1mo
- **Custom Date Range**: Flexible historical analysis date picker
- **Real-Time Analysis**: Immediate market data fetch and processing
- **Dynamic Visualizations**: Generated charts with LLM annotations
- **API Key Management**: Secure LLM provider credential configuration
- **Interactive Dashboard**: Modern responsive UI with results display

### Programmatic API
```python
from trading_graph import TradingGraph
from agent_state import AgentState

# Initialize graph
graph = TradingGraph()

# Create analysis state
state = AgentState(
    symbol="AAPL",
    timeframe="1h",
    start_date="2024-01-01",
    end_date="2024-11-24"
)

# Execute analysis
result = graph.graph.invoke(state)

# Access results
print(result['decision'])  # Final trade recommendation
print(result['entry'])     # Entry point
print(result['exit'])      # Exit point
```

## CONFIGURATION

### LLM Provider Setup (`default_config.py`)

The system supports multiple LLM providers through environment variables:

**OpenAI (GPT-4o)**:
```bash
export OPENAI_API_KEY="sk-..."
```

**Anthropic Claude**:
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

**Alibaba Qwen**:
```bash
export DASHSCOPE_API_KEY="sk-..."
```

### Configuration File Structure
```python
# default_config.py
MODELS = {
    "openai": "gpt-4o",
    "anthropic": "claude-3-5-sonnet",
    "qwen": "qwen-vl-max"
}
```

## USAGE EXAMPLES

### Example 1: Web Interface

```bash
# Start Flask server
python web_interface.py

# Open browser
# Navigate to http://localhost:5000
# Select asset (AAPL), timeframe (1h), date range
# Click "Analyze"
```

### Example 2: Python API - Stock Analysis

```python
from trading_graph import TradingGraph
from agent_state import AgentState

# Analyze Apple stock hourly
graph = TradingGraph()

state = AgentState(
    symbol="AAPL",
    timeframe="1h",
    start_date="2024-11-01",
    end_date="2024-11-24"
)

result = graph.graph.invoke(state)

print(f"Decision: {result['decision']}")      # LONG or SHORT
print(f"Entry: ${result['entry']}")
print(f"Exit: ${result['exit']}")
print(f"Stop Loss: ${result['stop_loss']}")
print(f"Rationale: {result['reasoning']}")
```

### Example 3: Cryptocurrency Analysis

```python
# Analyze Bitcoin daily
state = AgentState(
    symbol="BTC-USD",
    timeframe="1d",
    start_date="2024-10-01",
    end_date="2024-11-24"
)

result = graph.graph.invoke(state)
```

### Example 4: Commodity Analysis

```python
# Analyze Gold futures
state = AgentState(
    symbol="GC=F",
    timeframe="4h",
    start_date="2024-11-01",
    end_date="2024-11-24"
)

result = graph.graph.invoke(state)
```

## DATA FLOW DETAILS

### 1. Market Data Acquisition
- Fetches historical OHLCV (Open, High, Low, Close, Volume) data from Yahoo Finance
- Supports intraday (1m-4h) and daily/weekly/monthly timeframes
- Handles data validation and gap filling

### 2. Technical Indicator Computation
- TA-Lib calculates raw indicator values
- LLM interprets indicator signals in market context
- Converts numerical values into linguistic trading signals

### 3. Chart Generation
- **mplfinance** renders candlestick charts with:
  - OHLC price bars
  - Technical indicator plots below
  - Volume overlay
  - Custom color styling
- **Pillow** processes chart images for LLM vision analysis

### 4. Pattern Recognition
- LLM analyzes chart images using vision capabilities
- Identifies patterns against 12+ documented formations
- Validates patterns with volume and price action confirmation

### 5. Trend Analysis
- Detects major support/resistance levels
- Constructs trendlines from pivot points
- Measures angle of ascent/descent
- Assesses trend strength and reliability

### 6. Decision Synthesis
- Weights signals from all three specialized agents
- Applies risk management rules (stop-loss calculation)
- Combines qualitative and quantitative factors
- Generates final recommendation with confidence level

## STATE MANAGEMENT

The system uses TypedDict-based state schema (`agent_state.py`) for coordinating information across agents:

```python
class AgentState(TypedDict):
    symbol: str                    # Asset ticker (AAPL, BTC-USD, etc.)
    timeframe: str                 # Candle interval (1m, 5m, 1h, 1d, etc.)
    start_date: str                # Analysis start date (YYYY-MM-DD)
    end_date: str                  # Analysis end date (YYYY-MM-DD)

    # Analysis outputs (populated by agents)
    indicator_analysis: str        # Output from Indicator Agent
    pattern_analysis: str          # Output from Pattern Agent
    trend_analysis: str            # Output from Trend Agent

    # Charts (generated by agents)
    indicator_chart: Image         # Chart with indicators
    pattern_chart: Image           # Price pattern visualization
    trend_chart: Image             # Chart with trendlines

    # Final decision
    decision: str                  # LONG or SHORT
    entry: float                   # Entry price
    exit: float                    # Exit/target price
    stop_loss: float               # Stop-loss level
    risk_reward_ratio: float       # Exit - Entry / Entry - Stop Loss
    reasoning: str                 # Full rationale
```

## PROJECT STRUCTURE

```
QuantAgent/
├── trading_graph.py              # Main orchestrator (TradingGraph class)
├── web_interface.py              # Flask web application (1200+ lines)
├── graph_setup.py                # LangGraph workflow setup
├── graph_util.py                 # Technical analysis tools (400+ lines)
├── indicator_agent.py            # Indicator analysis agent
├── pattern_agent.py              # Pattern recognition agent
├── trend_agent.py                # Trend analysis agent
├── decision_agent.py             # Decision synthesis agent
├── agent_state.py                # State schema definition
├── default_config.py             # LLM configuration
├── color_style.py                # Chart color schemes
├── static_util.py                # Utility functions
├── requirements.txt              # Python dependencies
├── README.md / README_CN.md       # Full documentation
├── MANUAL.md                      # This man page
├── LICENSE                        # MIT License
├── index.html                     # Web UI (52KB)
├── templates/                     # Flask HTML templates
├── assets/                        # Images and diagrams
└── benchmark/                     # Test data and results
```

## DEPENDENCIES

Primary dependencies:
- langchain >= 0.0.300
- langgraph >= 0.0.20
- langchain-openai >= 0.0.9
- langchain-anthropic >= 0.1.0
- langchain-qwq >= 0.0.5
- yfinance >= 0.2.32
- ta-lib >= 0.4.28
- pandas >= 2.0.0
- numpy >= 1.24.0
- matplotlib >= 3.7.0
- mplfinance >= 0.12.10
- pillow >= 10.0.0
- flask >= 2.3.0

## IMPORTANT NOTES

### ⚠️ Disclaimer
- **Educational Purpose**: This system is designed for research and educational purposes only
- **Not Investment Advice**: Generated recommendations are NOT financial advice
- **Risk Warning**: Trading involves substantial risk. Past performance does not guarantee future results
- **Paper Trading**: Test in paper/simulation environment before real capital deployment
- **Regulatory Compliance**: Users are responsible for compliance with local trading regulations

### Best Practices
1. **Always validate** LLM recommendations with independent analysis
2. **Use appropriate position sizing** based on your risk tolerance
3. **Set proper stop-losses** to limit downside risk
4. **Monitor positions** actively rather than relying on automated signals
5. **Test thoroughly** on historical data before live trading

## SEE ALSO

- **GitHub Repository**: https://github.com/roqusanalytics/QuantAgent
- **Research Paper**: arXiv:2509.09995
- **TA-Lib Documentation**: https://ta-lib.org/
- **LangChain Documentation**: https://python.langchain.com/
- **LangGraph Documentation**: https://langchain-ai.github.io/langgraph/

## LICENSE

MIT License - See LICENSE file for details

## AUTHORS

Research by: Stony Brook University, Carnegie Mellon University, Yale University, University of British Columbia, Fudan University

Implementation by: roqusanalytics

## VERSION

Current Version: Research Implementation (November 2024)

---

**Last Updated**: November 24, 2024
**Status**: Active Development
