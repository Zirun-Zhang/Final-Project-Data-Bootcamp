# Final-Project-Data-Bootcamp - Chess AI
John, Alex, Paul

## Project Overview

For our final project, we developed a chess-playing AI using a convolutional neural network and reinforcement learning, using Stockfish to evaluate moves and to provide rewards during training.

We developed two versions of the model

V1: trained exclusively through self-play (trained with 6,044 games)
V2: through using self-play, playing against Stockfish, and a random move generator with varied starting positions and entropy regularlisaton (trained with 20,337 games) 

Our goal was to develop an AI that plays with a decent understanding of the board

## Contents

ChessAI_Final/ChessAI_V1.ipynb - Original model and training
ChessAI_Final/ChessAI_V2.ipynb - Second model and training
ChessAI_Final/ChessAIEDA.ipynb - Training data analysis visuals, and interactive gameplay against both models
ChessAI_Final/checkpoints/ - Trained model weights and training histories
Final_Report.pdf - Complete project write-up

## How to Run the Project

- Download this repository as a ZIP file and extract it
- Upload "ChessAI_Final" folder to Google Drive (My Drive)
- Open "ChessAIEDA" using Google Colab
- Run cells sequentially

## Playing against models

Navigate to the gameplay section at the bottom of `ChessAIEDA.ipynb` and choose the version you want to play against

## Libraries Used

- PyTorch
- Python-chess
- NumPy
- pandas
- Matplotlib
- Stockfish (training and evaluation)
