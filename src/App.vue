<template>
  <div id="app" class="min-vh-100 d-flex flex-column" style="background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);">
    <header class="bg-success text-white py-3 shadow">
      <div class="container">
        <div class="row align-items-center">
          <div class="col-md-6">
            <h1 class="mb-0">💰 Argent Suisse - Entraînement</h1>
          </div>
          <div class="col-md-6 text-end">
            <div class="d-flex justify-content-end align-items-center">
              <span class="me-3">Score: <strong>{{ score }}</strong> | Niveau: <strong>{{ level }}</strong></span>
              <div v-if="badges.length > 0">
                <span v-for="badge in badges" :key="badge" class="badge bg-warning me-1">{{ badge }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </header>

    <main class="flex-grow-1 py-4">
      <div class="container">
        <div v-if="!scenario" class="row justify-content-center">
          <div class="col-md-8">
            <div class="card shadow-lg border-0">
              <div class="card-body text-center p-5">
                <h2 class="card-title mb-4">Choisissez votre rôle</h2>
                <div class="row">
                  <div class="col-md-6">
                    <div class="card h-100 border-primary">
                      <div class="card-body">
                        <h5 class="card-title">🏪 Vendeur/Vendeuse</h5>
                        <p class="card-text">Vous devez rendre la monnaie exacte à vos clients.</p>
                        <button class="btn btn-primary btn-lg" @click="setScenario(1)">Commencer</button>
                      </div>
                    </div>
                  </div>
                  <div class="col-md-6">
                    <div class="card h-100 border-info">
                      <div class="card-body">
                        <h5 class="card-title">🛒 Acheteur/Acheteuse</h5>
                        <p class="card-text">Vérifiez si la monnaie rendue par le vendeur est correcte.</p>
                        <button class="btn btn-info btn-lg" @click="setScenario(2)">Commencer</button>
                      </div>
                    </div>
                  </div>
                </div>
                <div class="mt-4">
                  <label for="difficulty" class="form-label">Difficulté :</label>
                  <select id="difficulty" v-model="difficulty" class="form-select w-auto d-inline-block">
                    <option value="1">Facile</option>
                    <option value="2">Intermédiaire</option>
                    <option value="3">Difficile</option>
                  </select>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div v-else class="row">
          <div class="col-md-4">
            <div class="card shadow mb-4">
              <div class="card-header bg-light">
                <h5 class="mb-0">{{ scenario === 1 ? 'Rôle : Vendeur' : 'Rôle : Acheteur' }}</h5>
              </div>
              <div class="card-body">
                <p>{{ scenario === 1 ? 'Rendez la monnaie exacte.' : 'Vérifiez la monnaie rendue.' }}</p>
                <button class="btn btn-outline-secondary btn-sm" @click="reset">Changer de rôle</button>
              </div>
            </div>
            <div class="card shadow">
              <div class="card-header bg-light">
                <h5 class="mb-0">Difficulté</h5>
              </div>
              <div class="card-body">
                <p>{{ difficulty === 1 ? 'Facile : Prix ≤ 100 CHF, pas de centimes' : difficulty === 2 ? 'Intermédiaire : Prix ≤ 500 CHF, centimes' : 'Difficile : Prix > 500 CHF, centimes' }}</p>
              </div>
            </div>
          </div>
          <div class="col-md-8">
            <div v-if="!question" class="text-center">
              <button class="btn btn-success btn-lg" @click="generateQuestion">🚀 Démarrer l'exercice</button>
            </div>
            <div v-else class="card shadow-lg border-0">
              <div class="card-body p-4">
                <h4 class="card-title text-center mb-4">Exercice</h4>
                <div class="row mb-4">
                  <div class="col-md-6 text-center">
                    <div class="card bg-light">
                      <div class="card-body">
                        <h6>Objet acheté</h6>
                        <div class="emoji-display">{{ question.emoji }}</div>
                        <p class="text-muted mb-1">{{ question.context }}</p>
                        <p class="mt-2"><strong>{{ question.item }}</strong></p>
                      </div>
                    </div>
                  </div>
                  <div class="col-md-6 text-center">
                    <div class="card bg-light">
                      <div class="card-body">
                        <h6>Prix</h6>
                        <p class="display-4 text-primary"><strong>CHF {{ question.price.toFixed(2) }}</strong></p>
                      </div>
                    </div>
                  </div>
                </div>
                <div class="text-center mb-4">
                  <h6>Paiement</h6>
                  <img :src="'/images/' + question.payment + '.png'" alt="Paiement" :class="['bill', { 'coin': getValue(question.payment) <= 5, 'bill': getValue(question.payment) > 5 }]" class="img-fluid bill-large">
                </div>

                <div v-if="scenario === 1">
                  <h5 class="text-center mb-3">Rendez la monnaie</h5>
                  <div class="row">
                    <div class="col-md-6">
                      <div class="card">
                        <div class="card-header">Portemonnaie</div>
                        <div class="card-body">
                          <div class="d-flex flex-wrap justify-content-center">
                            <img v-for="coin in availableCoins" :key="coin" :src="'/images/' + coin + '.png'" alt="Pièce" :class="{ 'coin': getValue(coin) <= 5, 'bill': getValue(coin) > 5 }" draggable @dragstart="dragStart($event, coin)" class="m-1">
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="col-md-6">
                      <div class="card">
                        <div class="card-header">Monnaie rendue</div>
                        <div class="card-body">
                          <div class="border rounded p-3 min-vh-25 d-flex flex-wrap justify-content-center align-items-center" @drop="drop" @dragover.prevent>
                            <div v-for="(coin, index) in rendu" :key="index" class="m-1">
                              <img :src="'/images/' + coin + '.png'" alt="Pièce" :class="{ 'coin': getValue(coin) <= 5, 'bill': getValue(coin) > 5 }" @click="removeCoin(index)" class="cursor-pointer">
                            </div>
                            <p v-if="rendu.length === 0" class="text-muted mb-0">Déposez ici</p>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div class="text-center mt-3">
                    <button class="btn btn-primary" @click="checkRendu">Vérifier</button>
                  </div>
                </div>

                <div v-else>
                  <h5 class="text-center mb-3">Monnaie rendue</h5>
                  <div class="card bg-light mb-3">
                    <div class="card-body text-center">
                      <div class="d-flex flex-wrap justify-content-center mb-3">
                        <img v-for="coin in question.rendu" :key="coin" :src="'/images/' + coin + '.png'" alt="Pièce" :class="['rendu-item', { 'coin': getValue(coin) <= 5, 'bill': getValue(coin) > 5 }]" class="m-2">
                      </div>
                      <p class="h4 text-success"><strong>Total : CHF {{ totalRendu.toFixed(2) }}</strong></p>
                    </div>
                  </div>
                  <div class="card mb-3">
                    <div class="card-header">Référence</div>
                    <div class="card-body">
                      <div class="d-flex flex-wrap justify-content-center">
                        <img v-for="coin in availableCoins" :key="coin" :src="'/images/' + coin + '.png'" alt="Pièce" :class="{ 'coin': getValue(coin) <= 5, 'bill': getValue(coin) > 5 }" class="m-1">
                      </div>
                    </div>
                  </div>
                  <div class="text-center">
                    <p class="h5 mb-3">Est-ce juste ?</p>
                    <button class="btn btn-success me-2" @click="checkAnswer(true)">✅ Oui</button>
                    <button class="btn btn-danger" @click="checkAnswer(false)">❌ Non</button>
                  </div>
                </div>

                <div v-if="result !== null" class="mt-4 result-feedback" :class="{ 'success': result, 'error': !result }">
                  <div class="alert" :class="result ? 'alert-success' : 'alert-danger'">
                    <h5>{{ result ? 'Bravo !' : 'Dommage...' }}</h5>
                    <p>{{ result ? successMessage : 'Ce n\'est pas correct. Réessayez !' }}</p>
                    <div v-if="result" class="celebration">
                      🎉 +10 points !
                    </div>
                  </div>
                  <div class="text-center">
                    <button class="btn btn-primary" @click="generateQuestion">Nouvelle question</button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>

    <footer class="bg-dark text-white py-3 mt-auto">
      <div class="container text-center">
        <p class="mb-0">Exercice de rendu de monnaie suisse - Amusez-vous bien ! 🇨🇭</p>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      scenario: null,
      difficulty: 1,
      question: null,
      rendu: [],
      result: null,
      score: 0,
      successMessage: '',
      availableCoins: ['chf005', 'chf010', 'chf020', 'chf050', 'chf1', 'chf2', 'chf5', 'chf10', 'chf20', 'chf50', 'chf200']
    }
  },
  computed: {
    level() {
      return Math.floor(this.score / 50) + 1;
    },
    badges() {
      const b = [];
      if (this.score >= 50) b.push('Apprenti');
      if (this.score >= 100) b.push('Expert');
      if (this.score >= 200) b.push('Maître');
      if (this.score >= 500) b.push('Légende');
      return b;
    },
    totalRendu() {
      if (!this.question || !this.question.rendu) return 0;
      return this.question.rendu.reduce((sum, coin) => sum + this.getValue(coin), 0);
    }
  },
  methods: {
    getValue(coin) {
      const val = coin.replace('chf', '');
      if (val.startsWith('0')) return parseInt(val) / 100;
      return parseInt(val);
    },
    setScenario(sc) {
      this.scenario = sc;
      this.question = null;
      this.result = null;
    },
    reset() {
      this.scenario = null;
      this.question = null;
      this.result = null;
      this.rendu = [];
    },
    generateQuestion() {
      const items = [
        { name: 'Pain', emoji: '🍞', context: 'Vous êtes dans une boulangerie.' },
        { name: 'Café', emoji: '☕', context: 'Vous êtes dans un café.' },
        { name: 'Livre', emoji: '📖', context: 'Vous êtes dans une librairie.' },
        { name: 'Vêtement', emoji: '👕', context: 'Vous travaillez dans un magasin de vêtements.' }
      ];
      const item = items[Math.floor(Math.random() * items.length)];
      // Prix réalistes selon l'objet
      const priceRanges = {
        Pain: [2, 5],
        Café: [3, 6],
        Livre: [10, 35],
        Vêtement: [25, 120]
      };
      const [minBase, maxBase] = priceRanges[item.name] || [5, 50];
      let price = minBase + Math.random() * (maxBase - minBase);

      // Ajustement selon la difficulté
      if (this.difficulty === 1) {
        // Pas de centimes, prix réaliste bas
        price = Math.round(price);
      } else if (this.difficulty === 2) {
        // Avec centimes, prix modéré
        price = Math.round(price * 100) / 100;
      } else {
        // Difficulté élevée : prix plus élevé (achat en volume)
        price = Math.round((price * (1 + Math.random() * 2)) * 100) / 100;
      }
      const payments = ['chf5', 'chf10', 'chf20', 'chf50', 'chf200'];
      const payment = payments[Math.floor(Math.random() * payments.length)];
      const paymentValue = this.getValue(payment);
      if (paymentValue < price) return this.generateQuestion(); // retry
      this.question = {
        item: item.name,
        emoji: item.emoji,
        context: item.context,
        price: price,
        payment: payment
      };
      if (this.scenario === 2) {
        const change = paymentValue - price;
        // Générer rendu faux ou vrai
        const isCorrect = Math.random() > 0.5;
        this.question.rendu = this.generateRendu(change, isCorrect);
        this.question.correct = isCorrect;
      }
      this.result = null;
      this.rendu = [];
    },
    generateRendu(amount, correct) {
      // Simple génération de rendu
      const coins = [200, 50, 20, 10, 5, 2, 1, 0.5, 0.2, 0.1, 0.05];
      let rendu = [];
      let remaining = amount;
      for (let coin of coins) {
        while (remaining >= coin) {
          let code = 'chf';
          if (coin < 1) {
            code += (coin * 100).toString().padStart(3, '0');
          } else {
            code += coin.toString();
          }
          rendu.push(code);
          remaining -= coin;
        }
      }
      if (!correct) {
        // Ajouter ou enlever une pièce au hasard
        if (rendu.length > 0) {
          const idx = Math.floor(Math.random() * rendu.length);
          rendu.splice(idx, 1);
        }
      }
      return rendu;
    },
    dragStart(event, coin) {
      event.dataTransfer.setData('coin', coin);
    },
    drop(event) {
      const coin = event.dataTransfer.getData('coin');
      this.rendu.push(coin);
    },
    removeCoin(index) {
      this.rendu.splice(index, 1);
    },
    checkRendu() {
      const paymentValue = this.getValue(this.question.payment);
      const change = paymentValue - this.question.price;
      const totalRendu = this.rendu.reduce((sum, coin) => sum + this.getValue(coin), 0);
      this.result = Math.abs(totalRendu - change) < 0.01;
      if (this.result) {
        this.score += 10;
        this.successMessage = this.getRandomSuccessMessage();
      }
    },
    checkAnswer(answer) {
      this.result = answer === this.question.correct;
      if (this.result) {
        this.score += 10;
        this.successMessage = this.getRandomSuccessMessage();
      }
    },
    getRandomSuccessMessage() {
      const messages = [
        'Excellent ! Vous êtes un pro du rendu de monnaie !',
        'Bravo ! Vous maîtrisez les pièces et billets.',
        'Super ! Continuez comme ça.',
        'Fantastique ! Vous avez l\'œil pour les montants.',
        'Génial ! Vous êtes doué en calcul mental.'
      ];
      return messages[Math.floor(Math.random() * messages.length)];
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

.result-feedback {
  animation: fadeIn 0.5s ease-in;
}

.success {
  background-color: #d4edda;
  border: 1px solid #c3e6cb;
  border-radius: 0.25rem;
  padding: 1rem;
}

.error {
  background-color: #f8d7da;
  border: 1px solid #f5c6cb;
  border-radius: 0.25rem;
  padding: 1rem;
}

.celebration {
  font-size: 1.5rem;
  color: #28a745;
  animation: bounce 1s ease-in-out;
}

.coin {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  object-fit: cover;
  cursor: grab;
  margin: 0.25rem;
}

.bill {
  width: 160px;
  height: 70px;
  object-fit: contain;
  cursor: grab;
  margin: 0.25rem;
}

.bill-large {
  max-width: 260px;
  max-height: 120px;
}

.emoji-display {
  font-size: 4rem;
  text-align: center;
}

.cursor-pointer {
  cursor: pointer;
}

.min-vh-25 {
  min-height: 25vh;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}
</style>