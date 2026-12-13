```cpp
/**
 * @file     ChamathPesara.character
 * @engine   LifeEngine v1.0
 * @author   Still compiling...
 * @lore     Spawned in Sri Lanka. Ships the project,
 *           then writes the docs. Both properly.
 */

#pragma once
#include <Web/MERN.h>
#include <Mobile/Android.h>
#include <AI/MachineLearning.h>
#include <Design/UI.h>

class ChamathPesara : public Developer {

public:

    /* ── Identity ─────────────────────────────────────────── */
    const std::string name       = "Chamath";
    const std::string alias      = "ChamathPesara";
    const std::string origin     = "Sri Lanka 🇱🇰";
    const std::string guild      = "Rajarata University of Sri Lanka 🎓";

    /* ── Skill Tree ───────────────────────────────────────── */
    Skill web[4]    = { "MongoDB", "Express", "React", "Node.js" };
    Skill mobile[3] = { "Android", "Kotlin", "Firebase" };
    Skill ml[3]     = { "TensorFlow", "TensorFlow Lite", "OpenCV" };

    /* ── Core Traits ──────────────────────────────────────── */
    bool ui_matters      = true;    // if it works but looks bad, keep going
    bool writes_readmes  = true;    // you're looking at one
    bool asks_why        = true;    // why this pooling layer? why this callback?

    /* ── Completed Quests ─────────────────────────────────── */
    Quest completed[4] = {
        { "AirCheck",     "Respiratory sound classifier on Android" },  // 🫁
        { "SkyBook",      "MERN flight reservation system"        },   // ✈️
        { "Cee-Weather",  "MERN weather app with map picking"     },   // 🌦️
        { "Chilli Vision","Plant growth tracking with OpenCV"     },   // 🌶️
    };

    /* ── Active Quest ─────────────────────────────────────── */
    Quest active = { "Schedule Manager", "Chatbot reminders in Flutter" };  // ⏰

    /* ── Lore ─────────────────────────────────────────────── */
    void philosophy() {
        std::cout << "Build it well. Then document it well. 🚀" << std::endl;
    }
};
```
