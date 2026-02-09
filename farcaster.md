# güncelleme
sudo apt update && sudo apt upgrade -y

# screen içersinde hubble çalıtırıyoruz.
screen -S warp
curl -sSL https://download.thehubble.xyz/bootstrap.sh | bash
# Sırasıyla: ethereum ve optimism RPC giriyoruz.

cd hubble
./hubble.sh up
