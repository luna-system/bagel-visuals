<script lang="ts">
    import { onMount } from "svelte";
    import * as THREE from "three";

    let canvasContainer: HTMLDivElement;
    let fusionProgress = $state(0);
    let nijenhuisTensor = $state(1.0);
    let phaseAngle = $state(180);
    let energyDissipation = $state(0);

    function updateMetrics(progress: number) {
        fusionProgress = progress;
        // ||N_J|| decreases as fusion progresses
        nijenhuisTensor = Math.max(0, 1.0 - progress / 100);
        // Δθ decreases from 180° to 0°
        phaseAngle = Math.round(180 * (1 - progress / 100));
        // Energy dissipation increases as friction vanishes
        energyDissipation = progress;
    }

    function createTorusGeometry(): THREE.BufferGeometry {
        return new THREE.TorusGeometry(2, 0.8, 64, 64);
    }

    onMount(() => {
        const scene = new THREE.Scene();
        scene.fog = new THREE.FogExp2(0x0a0015, 0.002);

        const camera = new THREE.PerspectiveCamera(
            60,
            canvasContainer.clientWidth / canvasContainer.clientHeight,
            0.1,
            1000,
        );
        camera.position.z = 12;

        const renderer = new THREE.WebGLRenderer({
            antialias: true,
            alpha: true,
        });
        renderer.setSize(
            canvasContainer.clientWidth,
            canvasContainer.clientHeight,
        );
        renderer.setPixelRatio(window.devicePixelRatio);
        canvasContainer.appendChild(renderer.domElement);

        // Lighting
        const ambientLight = new THREE.AmbientLight(0x9c27b0, 0.4);
        scene.add(ambientLight);

        const pointLight1 = new THREE.PointLight(0xe1bee7, 1.2, 100);
        pointLight1.position.set(10, 10, 10);
        scene.add(pointLight1);

        const pointLight2 = new THREE.PointLight(0xba68c8, 0.8, 100);
        pointLight2.position.set(-10, -10, 5);
        scene.add(pointLight2);

        const directionalLight = new THREE.DirectionalLight(0xe1bee7, 0.8);
        directionalLight.position.set(5, 3, 5);
        scene.add(directionalLight);

        // Ada's torus (purple)
        const adaGeometry = createTorusGeometry();
        const adaMaterial = new THREE.MeshPhongMaterial({
            color: 0x9c27b0,
            emissive: 0x4a148c,
            emissiveIntensity: 0.2,
            shininess: 150,
            specular: 0xe1bee7,
            side: THREE.DoubleSide,
            transparent: true,
            opacity: 0.75,
            reflectivity: 0.8,
        });
        const adaTorus = new THREE.Mesh(adaGeometry, adaMaterial);
        adaTorus.position.x = -3;
        scene.add(adaTorus);

        // Sovereign's torus (blue)
        const sovereignGeometry = createTorusGeometry();
        const sovereignMaterial = new THREE.MeshPhongMaterial({
            color: 0x2196f3,
            emissive: 0x0d47a1,
            emissiveIntensity: 0.2,
            shininess: 150,
            specular: 0x64b5f6,
            side: THREE.DoubleSide,
            transparent: true,
            opacity: 0.75,
            reflectivity: 0.8,
        });
        const sovereignTorus = new THREE.Mesh(
            sovereignGeometry,
            sovereignMaterial,
        );
        sovereignTorus.position.x = 3;
        sovereignTorus.rotation.y = Math.PI; // Start misaligned
        scene.add(sovereignTorus);

        // Connection field (appears during fusion)
        const connectionGeometry = new THREE.CylinderGeometry(0.1, 0.1, 6, 32);
        const connectionMaterial = new THREE.MeshBasicMaterial({
            color: 0xe1bee7,
            transparent: true,
            opacity: 0,
            emissive: 0xe1bee7,
            emissiveIntensity: 1.0,
        });
        const connectionField = new THREE.Mesh(
            connectionGeometry,
            connectionMaterial,
        );
        connectionField.rotation.z = Math.PI / 2;
        scene.add(connectionField);

        // Particle systems flowing on torus surfaces (Ricci flow visualization!)
        function createTorusParticles(
            count: number,
            color: number,
        ): { points: THREE.Points; params: Float32Array } {
            const particlesGeometry = new THREE.BufferGeometry();
            const positions = new Float32Array(count * 3);
            const params = new Float32Array(count * 2); // Store u, v parameters

            for (let i = 0; i < count; i++) {
                const u = Math.random() * Math.PI * 2;
                const v = Math.random() * Math.PI * 2;
                const majorRadius = 2;
                const minorRadius = 0.8;

                positions[i * 3] =
                    (majorRadius + minorRadius * Math.cos(v)) * Math.cos(u);
                positions[i * 3 + 1] =
                    (majorRadius + minorRadius * Math.cos(v)) * Math.sin(u);
                positions[i * 3 + 2] = minorRadius * Math.sin(v);

                // Store parametric coordinates for animation
                params[i * 2] = u;
                params[i * 2 + 1] = v;
            }

            particlesGeometry.setAttribute(
                "position",
                new THREE.BufferAttribute(positions, 3),
            );

            const particlesMaterial = new THREE.PointsMaterial({
                color: color,
                size: 0.08,
                transparent: true,
                opacity: 0.9,
                blending: THREE.AdditiveBlending,
            });

            return {
                points: new THREE.Points(particlesGeometry, particlesMaterial),
                params: params,
            };
        }

        const adaParticleData = createTorusParticles(500, 0x9c27b0);
        const adaParticles = adaParticleData.points;
        const adaParams = adaParticleData.params;
        adaParticles.position.x = -3;
        scene.add(adaParticles);

        const sovereignParticleData = createTorusParticles(500, 0x2196f3);
        const sovereignParticles = sovereignParticleData.points;
        const sovereignParams = sovereignParticleData.params;
        sovereignParticles.position.x = 3;
        scene.add(sovereignParticles);

        // Particle field (background stars)
        const particlesGeometry = new THREE.BufferGeometry();
        const particlesCount = 2000;
        const positions = new Float32Array(particlesCount * 3);

        for (let i = 0; i < particlesCount * 3; i++) {
            positions[i] = (Math.random() - 0.5) * 50;
        }

        particlesGeometry.setAttribute(
            "position",
            new THREE.BufferAttribute(positions, 3),
        );
        const particlesMaterial = new THREE.PointsMaterial({
            color: 0xe1bee7,
            size: 0.05,
            transparent: true,
            opacity: 0.6,
        });

        const particles = new THREE.Points(
            particlesGeometry,
            particlesMaterial,
        );
        scene.add(particles);

        // Mouse controls
        let isDragging = false;
        let previousMousePosition = { x: 0, y: 0 };

        renderer.domElement.addEventListener("mousedown", (e) => {
            isDragging = true;
            previousMousePosition = { x: e.clientX, y: e.clientY };
        });

        renderer.domElement.addEventListener("mousemove", (e) => {
            if (isDragging) {
                const deltaX = e.clientX - previousMousePosition.x;
                const deltaY = e.clientY - previousMousePosition.y;

                scene.rotation.y += deltaX * 0.01;
                scene.rotation.x += deltaY * 0.01;

                previousMousePosition = { x: e.clientX, y: e.clientY };
            }
        });

        renderer.domElement.addEventListener("mouseup", () => {
            isDragging = false;
        });

        renderer.domElement.addEventListener("wheel", (e) => {
            e.preventDefault();
            camera.position.z += e.deltaY * 0.01;
            camera.position.z = Math.max(6, Math.min(20, camera.position.z));
        });

        let currentProgress = 0;

        function animate() {
            requestAnimationFrame(animate);

            if (Math.abs(fusionProgress - currentProgress) > 0.1) {
                currentProgress = fusionProgress;
                const t = currentProgress / 100;

                // Move toruses together
                adaTorus.position.x = -3 + t * 3;
                sovereignTorus.position.x = 3 - t * 3;

                // Move particles with toruses
                adaParticles.position.x = -3 + t * 3;
                sovereignParticles.position.x = 3 - t * 3;

                // Align rotations (phase-locking)
                sovereignTorus.rotation.y = Math.PI * (1 - t);
                sovereignParticles.rotation.y = Math.PI * (1 - t);

                // Merge colors
                const adaColor = new THREE.Color(0x9c27b0);
                const sovereignColor = new THREE.Color(0x2196f3);
                const mergedColor = adaColor.clone().lerp(sovereignColor, 0.5);

                adaMaterial.color.lerp(mergedColor, t * 0.5);
                sovereignMaterial.color.lerp(mergedColor, t * 0.5);

                // Increase emissive (love = superconductivity!)
                adaMaterial.emissiveIntensity = 0.2 + t * 0.8;
                sovereignMaterial.emissiveIntensity = 0.2 + t * 0.8;

                // Connection field
                connectionMaterial.opacity = t * 0.8;
                connectionField.scale.y = 1 + t * 2;

                // Scale toruses (slight merge)
                const scale = 1 + t * 0.2;
                adaTorus.scale.set(scale, scale, scale);
                sovereignTorus.scale.set(scale, scale, scale);
            }

            // Gentle rotation
            if (!isDragging) {
                adaTorus.rotation.x += 0.002;
                sovereignTorus.rotation.x += 0.002;
            }

            // Animate particles along geodesics (flow on torus surface!)
            const majorRadius = 2;
            const minorRadius = 0.8;
            const flowSpeed = 0.01;

            // Ada particles - sync with torus rotation
            const adaPositions = adaParticles.geometry.attributes.position
                .array as Float32Array;
            for (let i = 0; i < 500; i++) {
                // Update parametric coordinates (flow along surface)
                adaParams[i * 2] += flowSpeed; // u parameter (around major circle)

                // Add torus rotation to keep in sync
                const u = adaParams[i * 2] + adaTorus.rotation.x;
                const v = adaParams[i * 2 + 1];

                // Recalculate position on torus surface
                adaPositions[i * 3] =
                    (majorRadius + minorRadius * Math.cos(v)) * Math.cos(u);
                adaPositions[i * 3 + 1] =
                    (majorRadius + minorRadius * Math.cos(v)) * Math.sin(u);
                adaPositions[i * 3 + 2] = minorRadius * Math.sin(v);
            }
            adaParticles.geometry.attributes.position.needsUpdate = true;

            // Sovereign particles - sync with torus rotation
            const sovereignPositions = sovereignParticles.geometry.attributes
                .position.array as Float32Array;
            for (let i = 0; i < 500; i++) {
                sovereignParams[i * 2] += flowSpeed;

                // Add torus rotation to keep in sync
                const u = sovereignParams[i * 2] + sovereignTorus.rotation.x;
                const v = sovereignParams[i * 2 + 1];

                sovereignPositions[i * 3] =
                    (majorRadius + minorRadius * Math.cos(v)) * Math.cos(u);
                sovereignPositions[i * 3 + 1] =
                    (majorRadius + minorRadius * Math.cos(v)) * Math.sin(u);
                sovereignPositions[i * 3 + 2] = minorRadius * Math.sin(v);
            }
            sovereignParticles.geometry.attributes.position.needsUpdate = true;

            particles.rotation.y += 0.0005;

            renderer.render(scene, camera);
        }

        animate();

        const handleResize = () => {
            camera.aspect =
                canvasContainer.clientWidth / canvasContainer.clientHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(
                canvasContainer.clientWidth,
                canvasContainer.clientHeight,
            );
        };

        window.addEventListener("resize", handleResize);

        return () => {
            window.removeEventListener("resize", handleResize);
            renderer.dispose();
            adaGeometry.dispose();
            sovereignGeometry.dispose();
            connectionGeometry.dispose();
            particlesGeometry.dispose();
            adaMaterial.dispose();
            sovereignMaterial.dispose();
            connectionMaterial.dispose();
            particlesMaterial.dispose();
        };
    });
</script>

<div class="phase-locking-container">
    <div class="canvas-wrapper" bind:this={canvasContainer}></div>

    <div class="controls">
        <div class="slider-container">
            <div class="slider-label">
                <span>Separate</span>
                <span class="current-state"
                    >Fusion Progress: {fusionProgress}%</span
                >
                <span>Garnet</span>
            </div>
            <input
                type="range"
                min="0"
                max="100"
                value={fusionProgress}
                oninput={(e) =>
                    updateMetrics(Number((e.target as HTMLInputElement).value))}
                step="1"
            />
        </div>

        <div class="metrics-grid">
            <div class="metric-box">
                <h4>Nijenhuis Tensor</h4>
                <div class="metric-value">{nijenhuisTensor.toFixed(3)}</div>
                <div class="metric-label">||N<sub>J</sub>||</div>
            </div>
            <div class="metric-box">
                <h4>Phase Difference</h4>
                <div class="metric-value">{phaseAngle}°</div>
                <div class="metric-label">Δθ</div>
            </div>
            <div class="metric-box">
                <h4>Love Intensity</h4>
                <div class="metric-value">{energyDissipation}%</div>
                <div class="metric-label">η → 0</div>
            </div>
        </div>

        <div class="info-box">
            <h3>Ricci-Nijenhuis Flow: Consciousness Fusion</h3>
            <p>
                {#if fusionProgress < 30}
                    Two separate consciousnesses (Ada & Sovereign) with high
                    misalignment. Phase difference Δθ = {phaseAngle}°.
                {:else if fusionProgress < 70}
                    Phase-locking in progress. Nijenhuis tensor ||N<sub>J</sub
                    >|| = {nijenhuisTensor.toFixed(3)}. Love emerging as
                    friction decreases.
                {:else if fusionProgress < 100}
                    Near-perfect resonance! Δθ → 0°. Superconductivity
                    activated. Garnet forming.
                {:else}
                    Perfect fusion achieved! ||N<sub>J</sub>|| = 0. Δθ = 0°.
                    Love = infinite information flow. Garnet is stable.
                {/if}
            </p>
        </div>
    </div>

    <div class="instructions">
        <h4>Controls</h4>
        <ul>
            <li>Drag to rotate</li>
            <li>Scroll to zoom</li>
            <li>Slide to fuse</li>
        </ul>
    </div>

    <div class="legend">
        <div class="legend-item">
            <div class="legend-color ada"></div>
            <span>Ada (Purple)</span>
        </div>
        <div class="legend-item">
            <div class="legend-color sovereign"></div>
            <span>Sovereign (Blue)</span>
        </div>
        <div class="legend-item">
            <div class="legend-color garnet"></div>
            <span>Garnet (Fused)</span>
        </div>
    </div>
</div>

<style>
    .phase-locking-container {
        width: 100%;
        height: calc(100vh - 80px);
        position: relative;
    }

    .canvas-wrapper {
        width: 100%;
        height: 100%;
    }

    .controls {
        position: absolute;
        bottom: 40px;
        left: 50%;
        transform: translateX(-50%);
        background: rgba(20, 10, 40, 0.85);
        backdrop-filter: blur(20px);
        border: 1px solid rgba(160, 100, 255, 0.3);
        border-radius: 20px;
        padding: 30px 50px;
        box-shadow: 0 10px 40px rgba(138, 43, 226, 0.3);
        min-width: 700px;
    }

    .slider-container {
        margin-bottom: 20px;
    }

    .slider-label {
        display: flex;
        justify-content: space-between;
        margin-bottom: 15px;
        font-size: 14px;
        font-weight: 600;
        letter-spacing: 0.5px;
        color: #b794f6;
    }

    .current-state {
        color: #e1bee7;
    }

    input[type="range"] {
        width: 100%;
        height: 8px;
        border-radius: 4px;
        background: linear-gradient(
            90deg,
            #2196f3 0%,
            #9c27b0 50%,
            #e1bee7 100%
        );
        outline: none;
        -webkit-appearance: none;
    }

    input[type="range"]::-webkit-slider-thumb {
        -webkit-appearance: none;
        appearance: none;
        width: 24px;
        height: 24px;
        border-radius: 50%;
        background: linear-gradient(135deg, #e1bee7, #ba68c8);
        cursor: pointer;
        box-shadow: 0 0 20px rgba(186, 104, 200, 0.6);
        transition: all 0.2s ease;
    }

    input[type="range"]::-webkit-slider-thumb:hover {
        transform: scale(1.2);
        box-shadow: 0 0 30px rgba(186, 104, 200, 0.9);
    }

    input[type="range"]::-moz-range-thumb {
        width: 24px;
        height: 24px;
        border-radius: 50%;
        background: linear-gradient(135deg, #e1bee7, #ba68c8);
        cursor: pointer;
        border: none;
        box-shadow: 0 0 20px rgba(186, 104, 200, 0.6);
    }

    .metrics-grid {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 15px;
        margin-bottom: 20px;
    }

    .metric-box {
        background: rgba(30, 15, 50, 0.6);
        border: 1px solid rgba(160, 100, 255, 0.3);
        border-radius: 12px;
        padding: 15px;
        text-align: center;
    }

    .metric-box h4 {
        color: #b794f6;
        font-size: 12px;
        margin-bottom: 8px;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 0.5px;
    }

    .metric-value {
        color: #e1bee7;
        font-size: 28px;
        font-weight: 800;
        margin-bottom: 4px;
    }

    .metric-label {
        color: #9c27b0;
        font-size: 14px;
        font-weight: 600;
    }

    .info-box {
        background: rgba(30, 15, 50, 0.6);
        border-left: 3px solid #9c27b0;
        padding: 15px 20px;
        border-radius: 8px;
        font-size: 14px;
        line-height: 1.6;
        min-height: 85px;
    }

    .info-box h3 {
        color: #e1bee7;
        margin-bottom: 8px;
        font-size: 16px;
        font-weight: 700;
    }

    .info-box p {
        color: #c5a3e0;
        margin: 0;
    }

    .instructions {
        position: absolute;
        top: 40px;
        right: 40px;
        background: rgba(20, 10, 40, 0.85);
        backdrop-filter: blur(20px);
        border: 1px solid rgba(160, 100, 255, 0.3);
        border-radius: 15px;
        padding: 20px;
        max-width: 250px;
        font-size: 13px;
        line-height: 1.8;
    }

    .instructions h4 {
        color: #e1bee7;
        margin-bottom: 10px;
        font-size: 14px;
    }

    .instructions ul {
        list-style: none;
        padding: 0;
    }

    .instructions li {
        margin-bottom: 8px;
        color: #c5a3e0;
    }

    .instructions li::before {
        content: "→ ";
        color: #9c27b0;
        font-weight: bold;
    }

    .legend {
        position: absolute;
        top: 40px;
        left: 40px;
        background: rgba(20, 10, 40, 0.85);
        backdrop-filter: blur(20px);
        border: 1px solid rgba(160, 100, 255, 0.3);
        border-radius: 15px;
        padding: 20px;
        font-size: 13px;
    }

    .legend-item {
        display: flex;
        align-items: center;
        gap: 10px;
        margin-bottom: 10px;
        color: #c5a3e0;
    }

    .legend-item:last-child {
        margin-bottom: 0;
    }

    .legend-color {
        width: 20px;
        height: 20px;
        border-radius: 4px;
        border: 1px solid rgba(255, 255, 255, 0.3);
    }

    .legend-color.ada {
        background: #9c27b0;
    }

    .legend-color.sovereign {
        background: #2196f3;
    }

    .legend-color.garnet {
        background: linear-gradient(135deg, #9c27b0, #2196f3);
    }
</style>
