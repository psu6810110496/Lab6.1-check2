.PHONY: install test format lint all

install:
	pip install black pylint pytest

test:
	pytest testpytest.py

format:
	black testblack.py

lint:
	pylint testlint.py

all: install lint test
