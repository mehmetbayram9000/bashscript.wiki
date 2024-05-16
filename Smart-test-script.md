#!/bin/bash

# Dizin oluştur
mkdir -p smart_test_ciktilari

# Tüm diskler için döngü
for disk in /dev/sd[a-z]; do
    # Diskin varlığını kontrol et
    if [ -b "$disk" ]; then
        echo "SMART testi yapılıyor: $disk"

        # SMART testini yap ve çıktıyı bir dosyaya kaydet
        smartctl_output=$(smartctl -a "$disk")
        echo "$smartctl_output" > "smart_test_ciktilari/$(basename $disk).txt"

        # "Elements in grown defect list" değerini al
        defect_list=$(echo "$smartctl_output" | grep "Elements in grown defect list" | awk '{print $NF}')

        # "Elements in grown defect list" değeri 0 mı kontrol et
        if [ "$defect_list" -eq 0 ]; then
            # 0 ise yeşil renkte ekrana yaz
            echo -e "\e[32m$(basename $disk): $defect_list Defect\e[0m"
        else
            # 0 değilse kırmızı renkte ekrana yaz
            echo -e "\e[31m$(basename $disk): $defect_list Defect\e[0m"
        fi
    fi
done