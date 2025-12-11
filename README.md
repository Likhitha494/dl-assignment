# Sequence-Step Visualizer — Hidden States

A simple, interactive web-based visualizer for understanding the evolution of hidden states in a Recurrent Neural Network (RNN). This tool demonstrates how a basic RNN processes a sequence of inputs step-by-step, showing the changes in the hidden state vector over time.

## Description

This project implements a minimal RNN visualizer using vanilla HTML, CSS, and JavaScript. It allows users to input a sequence, adjust the hidden size, randomize weights, and play through the steps to see how the hidden state evolves.

The RNN formula used is: `h_t = tanh(Wx * x_t + Wh * h_{t-1} + b)`

## Features

- Interactive input sequence editing
- Adjustable hidden state size (2-20)
- Step-by-step visualization with play/pause controls
- Thumbnail navigation for quick jumps
- Export functionality to JSON
- Responsive design

## Usage

1. Open `index.html` in a web browser.
2. Enter your input sequence (comma or space separated numbers).
3. Set the hidden size and click "Apply".
4. Click "Play" to animate through the steps.
5. Use the slider or thumbnails to jump to specific steps.
6. Randomize weights or export data as needed.

## How It Works

The visualizer computes the hidden states for each timestep using a simple RNN cell. The bar chart shows the current hidden state vector, with positive values in green and negative in red.

## Requirements

- A modern web browser with JavaScript enabled.

## Saving and Running Locally

You can save the HTML file and open it directly in your browser. No server required.

## Author

Assistant — single-file HTML you can save and open in browser.
