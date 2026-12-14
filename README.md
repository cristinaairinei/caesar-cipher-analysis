# Caesar Cipher Frequency Analysis

## Overview

A university project focused on breaking Caesar cipher encryption using statistical frequency analysis and mathematical similarity measures.

The main objective is to identify the most likely encryption shift without knowing the original key, by comparing the letter frequency distribution of encrypted text with standard English letter frequencies.

## Main Features

- Analysis of letter frequency distributions
- Identification of the most likely Caesar cipher shift
- Comparison with standard English letter frequencies
- Statistical analysis using Chi-squared distance
- Similarity evaluation using Cosine similarity
- Application of mathematical methods to cryptanalysis

## How It Works

The approach is based on the fact that letters in natural languages occur with different frequencies.

1. Analyze the frequency of letters in the encrypted text.
2. Consider the possible Caesar cipher shifts.
3. Compare the resulting frequency distributions with standard English letter frequencies.
4. Evaluate the distributions using Chi-squared distance and Cosine similarity.
5. Identify the most likely encryption shift based on the statistical results.

## Algorithms and Mathematical Concepts

### Chi-squared Distance

Measures the difference between observed and expected letter frequencies. A lower value indicates a closer match to the expected English letter distribution.

### Cosine Similarity

Measures the similarity between two frequency vectors. A higher similarity indicates a stronger match between the analyzed text and the expected distribution.

## Technologies & Concepts

- C Programming
- Cryptography and Cryptanalysis
- Frequency Analysis
- Statistical Methods
- Mathematical Algorithms
- String Processing

## What I Learned

This project helped me understand how statistical and mathematical methods can be applied to cryptography, while improving my algorithmic thinking, problem-solving and text-processing skills.

Developed as an extra credit project for the Object-Oriented Programming course.
