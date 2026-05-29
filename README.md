#include <Geode/Geode.hpp>
#include <Geode/modify/MenuLayer.hpp>

using namespace geode::prelude;

class $modify(MyMenuLayer, MenuLayer) {
    bool init() {
        if (!MenuLayer::init()) {
            return false;
        }

        auto winSize = CCDirector::sharedDirector()->getWinSize();

        auto label = CCLabelBMFont::create("Mazmal Mod", "bigFont.fnt");
        label->setPosition(winSize.width / 2, winSize.height - 40);
        label->setScale(0.5f);

        this->addChild(label);

        log::info("Mazmal Mod Loaded!");

        return true;
    }
};
