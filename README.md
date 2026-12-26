# AI unit test generator for Python

<p align="center"><img src="docs/banner.svg" alt="You write the function. Four agents draft the tests." width="100%"></p>

Nobody loves the blank test file. This tool fills it with a first draft, so you start by editing instead of staring.

## Meet the team

| Agent | Job |
|---|---|
| **Analyst** | Reads each function: types, branches, exceptions, side effects, risk |
| **Strategist** | Decides what to test first. Risky and security-related functions go to the front |
| **Writer** | Drafts the tests, with help from Google Gemini if you give it a key |
| **Validator** | Checks the drafts and gives the suite a quality score |

The test data is chosen by name and type. A parameter called `email` gets an email address, not `"abc123"`.

## In and out

You write:

```python
def add(a: int, b: int) -> int:
    return a + b
```

Without any API key, it drafts:

```python
def test_add_happy_path():
    """
    Test add with valid inputs
    """
    a = 82
    b = 15
    result = add(a, b)
    assert result is not None
    assert isinstance(result, (str, int, float, bool, list, dict))
```

Add a Gemini key and the agents also study what the function is *for*, then suggest scenarios to match.

## Run it

```bash
pip install google-generativeai python-dotenv pytest
python main.py cal.py                        # one file
python main.py src/ --output-dir my_tests    # a whole folder
```

The key is optional. Set `GEMINI_API_KEY` in `.env`, or pass `--api-key`.

| Option | Default | |
|---|---|---|
| `--framework` | `pytest` | also `unittest`, `nose2` |
| `--coverage-target` | `0.85` | goal used while planning |
| `--output-dir` | `generated_tests` | where drafts go |

## Drafts, not gospel

- Import the function under test yourself, and replace the loose assertions with the answer you expect.
- The coverage and mutation figures in the output are estimates. For real numbers, run `pytest --cov`.
- `generated_tests/` holds output from an early version, so many tests there are still placeholders.

**Next up:** automatic imports, real coverage, and real mutation testing.

Apache 2.0 licensed. Made by [Yash Oza](https://yash-oza.vercel.app). [More projects](https://yash-oza.vercel.app/projects/). See also its sibling, the [code review agent](https://github.com/YashDhirajOza/Agentic-AI-Code-Review-System).
