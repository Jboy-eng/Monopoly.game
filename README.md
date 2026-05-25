# 🎩 MONOPOLY - The Classic Board Game

A fully playable, single-player Monopoly game with intelligent AI opponents. Play against bots with different difficulty levels, trade properties, build houses and hotels, and bankrupt your opponents!

## 🎮 Play Now

[Live Demo](#) - *Replace with your Netlify URL after deployment*

## ✨ Features

- **Complete Monopoly Rules** - All 40 spaces, Chance/Community Chest cards, railroads, utilities, and taxes
- **Smart AI Opponents** - 5 difficulty levels (Dumb, Easy, Medium, Hard, Genius)
- **Trading System** - Trade properties and cash with bots (AI evaluates fair trades)
- **Auction System** - Sealed-bid auctions when players pass on buying
- **Building System** - Buy houses and hotels with even-building rules
- **Mortgage System** - Mortgage properties to raise cash

## 🎯 How to Play

### Setup
1. Choose your token
2. Add 1-5 bot opponents with varying difficulties
3. Click "Start Game"

### Gameplay
- **Roll Dice** - Click the dice 
- **Buy Properties** - Land on unowned property to buy or auction
- **Build Houses/Hotels** - Collect full color sets to build
- **Trade** - Negotiate property and cash trades with bots
- **Pay Rent** - Land on owned properties and pay rent

### Jail Rules
- Get out by rolling doubles, paying $50, or using a Get Out of Jail Free card
- Three failed attempts forces $50 payment

### Winning
- Last player with money wins
- Force opponents into bankruptcy through strategic play

## 🤖 Bot Difficulties

| Difficulty | Behavior |
|------------|----------|
| Dumb | Makes random decisions, accepts bad trades |
| Easy | Makes simple decisions, slightly generous |
| Medium | Plays fair, only accepts even trades |
| Hard | Strategic, demands advantage in trades |
| Genius | Highly strategic, demands significant advantage |

## 🕹️ Controls

| Action | Control |
|--------|---------|
| Roll Dice | Click button |
| End Turn | Click button  |
| Buy Property | Click Buy button |
| Build/Mortgage | Click Build button |
| Trade | Click Trade button |

## 🛠️ Technical Details

Built with:
- Vanilla JavaScript (no frameworks)
- HTML5 Canvas for board rendering
- Web Audio API for sound effects
- LocalStorage for save/load functionality

## 📁 File Structure
