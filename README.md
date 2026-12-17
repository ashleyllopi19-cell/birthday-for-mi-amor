index.html
# birthday-for-mi-amor
.heart {
  position: fixed;
  top: -40px;
  pointer-events: none;
  z-index: 10;
  animation: falling linear forwards;
}

@keyframes falling {
  0% {
    transform: translateY(-40px) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translateY(110vh) rotate(360deg);
    opacity: 0;
  }
}
function createHeart() {
  const heart = document.createElement("div");
  heart.classList.add("heart");

  const hearts = ["💗", "💕", "❤️", "💖", "💓"];
  heart.innerHTML = hearts[Math.floor(Math.random() * hearts.length)];

  heart.style.left = Math.random() * 95 + "vw";
  heart.style.fontSize = Math.random() * 15 + 15 + "px";
  heart.style.animationDuration = Math.random() * 3 + 4 + "s";

  document.body.appendChild(heart);

  setTimeout(() => {
    heart.remove();
  }, 7000);
}

setInterval(createHeart, 300);