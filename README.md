# index.html<!DOCTYPE html>
<html>
<body>
  <button onclick="bip()">Bấm kêu</button>
  <script>
    function bip() {
      const c = new AudioContext(), o = c.createOscillator();
      o.connect(c.destination); o.start(); o.stop(c.currentTime + 0.15);
    }
  </script>
</body>
</html>
