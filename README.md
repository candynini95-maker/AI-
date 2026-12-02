// === Compound Spur Gear - OpenSCAD ===
// All dimensions in mm

// --- Parameters ---
OD_outer   = 80;   // outer gear outer diameter
T_outer    = 12;   // outer gear thickness
N_outer    = 40;   // outer gear tooth count

OD_inner   = 36;   // pinion outer diameter
T_inner    = 20;   // pinion thickness (total height)
N_inner    = 18;   // pinion tooth count

bore_d     = 14;   // center bore diameter
tooth_h    = 2.2;  // tooth height (approx module*1.1)
tooth_w    = 3.0;  // tooth base width

// --- Tooth profile polygon (single tooth, centered at origin) ---
module tooth_profile(tw, th) {
    polygon(points=[
        [-tw/2, 0], [tw/2, 0],
        [tw/3,  th], [-tw/3, th]
    ]);
}

// --- Gear disk with teeth ---
module gear(od, n_teeth, thickness, tw, th) {
    pitch_r = od / 2 - th;
    difference() {
        union() {
            cylinder(h=thickness, d=od - th*2 + 0.5, center=false, $fn=80);
            for (i = [0 : n_teeth - 1]) {
                rotate([0, 0, i * 360 / n_teeth])
                translate([pitch_r, 0, 0])
                    linear_extrude(height=thickness)
                        tooth_profile(tw, th);
            }
        }
        // center bore
        translate([0, 0, -1])
            cylinder(h=thickness + 2, d=bore_d, center=false, $fn=40);
    }
}

// --- Assembly ---
color("Silver") {
    // Outer large gear (bottom layer)
    gear(OD_outer, N_outer, T_outer, tooth_w, tooth_h);

    // Inner pinion (full height, sits on top of outer base)
    gear(OD_inner, N_inner, T_inner, tooth_w * 0.7, tooth_h * 0.85);
}
