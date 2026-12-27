```tsx
/*
 * Filename: c:\PROJELER\HOOK_TEST\src\App.tsx
 * Path: c:\PROJELER\HOOK_TEST
 * Created Date: Sunday, December 27th 2026, 7:01:33 pm
 * Author: Burak
 * 
 */

import { useMemo, useState } from "react";
import { View, Text, Pressable, StyleSheet, StatusBar } from "react-native";

export default function App()
{
    /*
        useMemo bir hesaplamanın sonucunu saklar ve yalnızca bağımlılıkları değiştiğinde yeniden hesaplar.
    */

    // Sayı state'i her arttırıldığında toplam fonksiyonu yeniden hesaplanacak
    const [sayi, setSayi] = useState(1);

    // Toplam fonksiyonu yeniden render edilip edilmediğini öğrenmek için
    // sayac değerini arttırıp ekranı yeniden render edecek
    const [sayac, setSayac] = useState(0);

    // useMemo ile toplam fonksiyonu sadece sayi değiştiğinde yeniden hesaplanacak
    const toplam = useMemo(() =>
    {
        console.log("Toplam hesaplanıyor...");

        let sonuc = 0;
        for (let i = 1; i <= sayi * 1000000; i++)
        {
            sonuc += i;
        }
        return sonuc;
    },
    [sayi]); // sayi değeri değiştiğinde bu kısım yeniden hesaplanacak

    console.log("App render");

    return (
        <View style={styles.container}>
            <StatusBar barStyle="dark-content" animated={true} />

            <Text style={styles.text}>Toplam: {toplam}</Text>

            <Pressable style={styles.buton} onPress={() => setSayi((p) => p + 1)}>
                <Text style={styles.butonText}>Sayı: {sayi} (hesaplar)</Text>
            </Pressable>

            <Pressable style={styles.buton} onPress={() => setSayac((p) => p + 1)}>
                <Text style={styles.butonText}>Sayaç: {sayac} (hesaplamaz)</Text>
            </Pressable>
        </View>
    );
}

const styles = StyleSheet.create(
{
    container: {
        flex: 1,
        gap: 20,
        paddingTop: 50,
    },

    text: {
        textAlign: "center",
    },

    buton: {
        backgroundColor: "black",
        padding: 10,
        alignItems: "center",
    },

    butonText: {
        color: "white",
    },
})
```
