/*for https://eillasalho.se */

window.onscroll = () => {
    const activeFlag = "activeNAV";
    const fromTop = window.scrollY;
    const mainNavLinks = document.getElementById("smoothScroll").querySelectorAll("ul li a");

    let foundActiveSection = false;
    // check if we are above first
    const cur = mainNavLinks[0];
    const section = document.querySelector(cur.hash);
    if (fromTop < section.offsetTop) {
        for (const cur of mainNavLinks) {
            cur.classList.remove(activeFlag)
        }

        cur.classList.add(activeFlag);
        return;
    }

    // somewhere in the middle
    for (let i = 0; i < mainNavLinks.length - 1; ++i) {
        const cur = mainNavLinks[i];
        const next = mainNavLinks[i + 1];
        const section = document.querySelector(cur.hash);
        const nextSection= document.querySelector(next.hash);
        const sectionStop = nextSection.offsetTop;
        if ((section.offsetTop <= fromTop) &&
            (sectionStop > fromTop)) {
            cur.classList.add(activeFlag);
            foundActiveSection = true;
        } else {
            cur.classList.remove(activeFlag);
        }
    }

    if (foundActiveSection) {
        const last = mainNavLinks[mainNavLinks.length - 1];
        last.classList.remove(activeFlag);
    } else { // scroll is below last, just pick the last one
        const last = mainNavLinks[mainNavLinks.length - 1];
        last.classList.add(activeFlag);
    }
};