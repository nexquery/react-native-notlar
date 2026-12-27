```tsx
/*
 * Filename: c:\PROJELER\HOOK_TEST\src\App.tsx
 * Path: c:\PROJELER\HOOK_TEST
 * Created Date: Sunday, December 27th 2026, 7:01:33 pm
 * Author: Burak
 * 
 * Copyright (c) 2026 Your Company
 */

import { create } from "zustand";
import { memo, useState } from "react";
import { View, Text, Pressable, StyleSheet, StatusBar } from "react-native";
import { FlashList, ListRenderItemInfo } from "@shopify/flash-list";

// Seçim Propsu
type SecimProps = {
    secimler: number[];
    setSecimler: (secim: number) => void;
}

// Seçim yapılacak global state hooku
const useSecimStore = create<SecimProps>((set) => ({
    secimler: [],
    setSecimler: (secim: number) =>
    {
        // set kısmında (state) fonksiyonu ile SecimProps kısmına erişim sağlayabiliyoruz
        set((state) => ({
            secimler: state.secimler.includes(secim) 
                ? state.secimler.filter((item) => item !== secim)
                : [...state.secimler, secim]
        }))
    }
}));

// Seçim listesi
const SecimListesi = [
    "1", "2", "3", "4", "5", "6", "7", "8", "9"
]

export default function App()
{
    // Ekranda tekrar render edilen veri var mı görmek için
    const [deger, setDeger] = useState(0);

    console.log("----------------------------");
    return (
        <View style={styles.container}>
            <StatusBar barStyle="dark-content" animated={true} />
            
            {/* Ekranı yeniden render etmek için buton */}
            <Pressable style={styles.buton} onPress={() => setDeger((p) => p + 1)}>
                <Text style={{ color: 'white' }}>Seçim: {deger}</Text>
            </Pressable>
            
            {/* 
                FlashList ile render ediyoruz
                Zustand ile hook yazdığımız için bir kere render ediliyor başka render edilmiyor
                Memo kullanmasak da render edilmiyor
            */}
            <FlashList
                data={SecimListesi}
                renderItem={RenderItem}
                keyExtractor={(item) => item.toString()}
                numColumns={3}
            />

            {/* 
                FlashList yerine Map ile render ediyoruz
                Map ile render edince Secim fonksiyonu memo ile sarılmamışsa buton ile render ettiğimizde
                her seferinde yeniden render ediliyor
            
                {SecimListesi.map((item, index) => (
                    <Secim key={item} item={item} index={index} />
                ))}
            */}
        </View>
    );
}

/*
    RenderItem fonksiyonu ile seçim listesini render ediyoruz
    Secim fonksiyonunun içindeki zustand hookunu burada kullanırsak aşağıdaki hatayı alıyoruz;

    Rendered fewer hooks than expected. This may be caused by
    an accidental early return statement.

    Bu hatayı çözmek için ayrı bir fonksiyon oluşturup onu render ediyoruz
*/
function RenderItem({ item, index }: ListRenderItemInfo<string>)
{
    return <Secim item={item} index={index} />;
}

/*
    Secim fonksiyonu memo ile sarılmasada render edilmiyor.
    Bu durum sadece FlashList için geçerli.

    Map ile kullanıldığında memo yoksa render edilir, yeniden renderi önlemek için
    memo ile sarılması lazım.

    Her ihtimale karşı memo kullanılabilir
*/
const Secim = memo(function Secim({ item, index }: { item: string; index: number })
{
    const secili = useSecimStore((state) => state.secimler.includes(index));
    const setSecimler = useSecimStore((state) => state.setSecimler);

    console.log("RENDER INDEX", index);

    return (
        <View style={styles.cell}>
            <Pressable style={[styles.box, secili && styles.secili]} onPress={() => setSecimler(index)}>
                <Text style={styles.text}>{item}</Text>
            </Pressable>
        </View>
    );
})

const styles = StyleSheet.create(
{
    container: {
        flex: 1,
        gap: 20,
        paddingTop: 50,
    },

    cell: {
        margin: 10,
    },
    
    box: {
        height: 48,
        backgroundColor: "pink",
        justifyContent: "center",
        alignItems: "center",
        borderRadius: 999,
    },

    text: {
        textAlign: "center",
    },

    secili: {
        backgroundColor: "lightblue",
    },

    buton: {
        backgroundColor: 'black',
        padding: 10,
        alignItems: "center",
    },
})
```
